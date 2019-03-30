```
1. define.lua 的 TASK_TYPE 增加任务条件
2. avatar_detail 增加字段(如果此类型的任务有单独的任务次数)
3. server.lua.gateway.event.on_daily_reset 增加对任务次数的处理
4. 增加任务条件对应的操作类型 OPERATION.COLLECTION_SPIRIT_BEAD_TASK
5. 在 server.lua.gateway.task.task_mgr 中的 tbl_task_type_to_operation 加入处理
6. 在 server.lua.gateway.task.task_mgr 中的 accept_task 加上接任务前的判断
7. 在 server.lua.gateway.task.task_mgr 中的 create_mgr 时加上 xxxx_task_id (非0时表示当前身上有某类型的任务)
8. 在 server.lua.gateway.task.task_mgr 中的 tbl_task_type_dispatch_reward 增加任务派发奖励时的处理 (更新次数, 奖励翻倍...)
9. 在 server.lua.gateway.task.task_mgr 中的 tbl_task_type_reward_func 增加发奖励处理
10.在 common.logic.gamecondtion 下新增任务条件实现
```