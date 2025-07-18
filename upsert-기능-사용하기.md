Pocketbase SDK에서는 upsert를 지원하지 않으므로 직접 transaction 내에서 select 후 insert 또는 update 하는 동작을 구현해야합니다.

불편함을 줄이고자 pocketbase hook에서 사용 할 수 있는 upsert function을 공유합니다.

아래 파일을 `pb_hooks/libs/database.js`에 추가해주세요

```js
/// <reference path="../../pb_data/types.d.ts" />

/**
 * upsert 기능 구현
 *
 * ⚠️ 주의: collection api rule을 확인하지 않으므로 필요시 사용 전 hook level에서 권한 확인이 필요함
 *
 * @param {PocketBase} $app PocketBase 앱 인스턴스
 * @param {string} collectionNameOrId collection 이름 또는 id
 * @param {Object} recordData upsert할 레코드 데이터
 * @param {Array<string>} keys unique constraint로 사용할 필드 목록. 이 keys를 기준으로 레코드를 찾고, 없으면 새로 생성함
 * @return {Array<Record, boolean>} upsert된 레코드 객체, 새로 생성되었는지 여부 (true=inserted, false=updated)
 */
const upsert = ($app, collectionNameOrId, recordData, keys) => {
  const filter = keys.map(key => `${key}={:${key}}`).join(" && ");
  const filterValues = keys.reduce((acc, key) => {
    acc[key] = recordData[key];
    return acc;
  }, {});

  let record;
  let isNew = false;

  $app.runInTransaction((txApp) => {
    try {
      record = txApp.findFirstRecordByFilter(
        collectionNameOrId,
        filter,
        filterValues,
      );
    } catch (error) {
      // db에 없는 데이터 -> 생성하면 됨
      if (error.message.toLowerCase().includes("no rows in result set")) {
        const collection = txApp.findCollectionByNameOrId(collectionNameOrId);
        record = new Record(collection);
        for (const key in recordData) {
          record.set(key, recordData[key]);
        }
        txApp.save(record);
        isNew = true;
        return;
      }
      // 다른 에러는 그대로 던짐
      throw error;
    }

    // 이미 존재하는 레코드가 있으면 업데이트
    for (const key in recordData) {
      record.set(key, recordData[key]);
    }
    txApp.save(record);
    isNew = false;
  });

  return [record, isNew];
}

module.exports = {
  upsert,
};
```

이후 hook code에서 아래와 같이 사용 할 수 있습니다.

```js
routerAdd("POST", "/new-endpoint", (e) => {
  const db = require(`${__hooks}/libs/database.js`);  // 여기서 import 해서 사용 가능
  const recordData = JSON.parse(toString(e.request.body));
  const [record, isNew] = db.upsert($app, "collectionName", recordData, ["upsertKey1", "upsertKey2"]);
  const statusCode = isNew ? 201 : 200;

  return e.json(statusCode, record);
});
```