1. common\netimpl\common\bag\item.lua 增加  `新增字段` 字段的处理
2. server\lua\dbmgr\item_update.lua 中的 `DEFINE.ITEM_UPDATE_TYPE.DB_ITEM_ADD` 和 `DEFINE.ITEM_UPDATE_TYPE.DB_ITEM_MOD` 增加 `新增字段` 字段的处理
3. server\lua\dbmgr\item_load.lua 中的 get_item_field_value 增加  `新增字段` 字段的处理