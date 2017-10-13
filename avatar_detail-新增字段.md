1. 修改 netimpl.common.avatar_detail_client.lua 或 netimpl.common.avatar_detail_server.lua 新增对应的字段   
2. 数据库 tb_player_detail_pd 新增对应字段  
3. db_player_online.lua 新增对数据的读取处理  
4. deploy.common.update_define.lua 新增 类型定义
5. server.lua.dbmgr.db_player_update 增加相关处理  
