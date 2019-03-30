```
1. define.lua 增加
	HOLY_EQUIP = 6, -- 圣装
2. deploy/common/logic/item_load_func.lua 增加
	tbl_item_load_func[DEFINE.ITEM_LOAD_TYPE.HOLY_EQUIP] = require("netimpl.common.bag.holy_equip").create_response
3. deploy/common/netimpl/common/bag/下增加 holy_equip.lua 实现
4. deploy/server/lua/dbmgr/item_load.lua 增加
	tbl_item_load_func[DEFINE.ITEM_LOAD_TYPE.HOLY_EQUIP] = function(dbtable)
		local tb_items = dbtable.tb_items
		local owner_item_id_field_name = dbtable.owner_item_id_field_name

		local holy_equip = create_holy_equip()
		holy_equip.item_load_type = DEFINE.ITEM_LOAD_TYPE.HOLY_EQUIP
		holy_equip = get_item_field_value(tb_items, holy_equip)
		return holy_equip
	end
4. deploy/server/lua/gateway/bag/create_item.lua 增加
	tbl_new_item_func[DEFINE.ITEM_LOAD_TYPE.HOLY_EQUIP] = function(item_id)
		local holy_equip = create_holy_equip()
		holy_equip.item_id = item_id
		return holy_equip
	end

5. define.lua - ITEM_UPDATE_TYPE 增加
	CL_HOLY_EQUIP_ADD = 31,
	DB_HOLY_EQUIP_ADD = 32,

	CL_HOLY_EQUIP_MOD = 33,
	DB_HOLY_EQUIP_MOD = 34,

	CL_HOLY_EQUIP_DEL = 35,
	DB_HOLY_EQUIP_DEL = 36,

6. common\netimpl\common\bag\item_update.lua 增加 相应处理

7. deploy\server\lua\dbmgr\item_update.lua tbl_func[] 增加 相应处理
```