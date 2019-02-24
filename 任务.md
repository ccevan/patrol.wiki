#### 任务api

1. 添加任务

   - URL: /api/v1/task/addTask

   - Header: Authorization=[String]

   - Method: `POST`

   - Date Params:

     | 参数           | 必选 | 类型     | 描述                                          |
     | :------------- | :--- | :------- | --------------------------------------------- |
     | task_name      | 是   | string   | 任务名称                                      |
     | task_type      | 是   | int      | 任务类型 1:一次执行，2：每天，3：每周，4:每月 |
     | task_priority  | 否   | int      | 任务优先级 1：低，2：中，3：高                |
     | hours          | 是   | string   | 任务开始小时                                  |
     | minutes        | 是   | string   | 任务分钟                                      |
     | seconds        | 是   | string   | 任务开始小时                                  |
     | day_of_week    | 是   | string   | 每周的星期几                                  |
     | day_of_month   | 是   | string   | 每月的几号                                    |
     | start_datetime | 是   | datetime | 任务开始日期                                  |
     | end_datetime   | 是   | datetime | 任务结束日期                                  |
     | alarm_methods  | 是   | uuid     | 报警方式                                      |
     | task_desc      | 否   | string   | 任务描述                                      |
     | cameras        | 是   | list     | 相机id列表                                    |
     | groups         | 是   | list     | 分组id列表                                    |
     | items          | 是   | dict     | 检测项目列表                                  |

   - Success Response

     ```json
     {
         "code":0,
         "msg":"添加任务成功"
     }
     ```

   - Error Code:

   - Sample Call:

     ```javascript
     $.ajax({
         url:"http://host:port/api/v1/task/addTask",
         type:"post",
         async: false,
         contentType:"multipart/json",
         data : {
             "task_name":"task2",
             "task_type":1,
             "hours":"12",
             "minutes":"0",
             "seconds":"0",
             "day_of_week":"2",
             "task_priority":1,
     
             "cameras":["ee06c728ee0d4001939e2a705c916ae7","8d6b1bbe32c849dfbd8d68b116b9b977"],
             "groups":[],
             "items":[
                         {"item": "fde8aa16a10540fda16faa15bc4f7753", "value": 50},
                         {"item": "fe0fa1469db1474b99386dc98426d2a7", "value": 10}
                     ]
         },
         dataType:"json",
         success:function(data){
         //请求成功处理
         },
         error:function(){
             //请求出错处理
         }
     });
     ```

   - Note:

2. 修改任务

   - URL: /api/v1/task/updateTaskById

   - Header: Authorization=[String]

   - Method: `POST`

   - Date Params:

     | 参数           | 必选 | 类型     | 描述                                          |
     | :------------- | :--- | :------- | --------------------------------------------- |
     | task_id        | 是   | uuid     | 任务名称                                      |
     | task_name      | 否   | string   | 任务名称                                      |
     | task_type      | 是   | int      | 任务类型 1:一次执行，2：每天，3：每周，4:每月 |
     | task_priority  | 否   | int      | 任务优先级 1：低，2：中，3：高                |
     | hours          | 否   | string   | 任务开始小时                                  |
     | minutes        | 否   | string   | 任务分钟                                      |
     | seconds        | 否   | string   | 任务开始小时                                  |
     | day_of_week    | 否   | string   | 每周的星期几                                  |
     | day_of_month   | 否   | string   | 每月的几号                                    |
     | start_datetime | 否   | datetime | 任务开始日期                                  |
     | end_datetime   | 否   | datetime | 任务结束日期                                  |
     | alarm_methods  | 否   | uuid     | 报警方式                                      |
     | task_desc      | 否   | string   | 任务描述                                      |
     | cameras        | 否   | list     | 相机id列表                                    |
     | groups         | 否   | list     | 分组id列表                                    |
     | items          | 否   | dict     | 检测项目列表                                  |

   - Success Response

     ```json
     {
         "code":0,
         "msg":"修改任务成功"
     }
     ```

   - Error Code:

   - Sample Call:

     ```javascript
     $.ajax({
         url:"http://host:port/api/v1/task/updateTaskById",
         type:"post",
         async: false,
         contentType:"multipart/json",
         data : {
             "task_name":"task2",
             "task_type":1,
             "hours":"12",
             "minutes":"0",
             "seconds":"0",
             "day_of_week":"2",
             "task_priority":1,
     
             "cameras":["ee06c728ee0d4001939e2a705c916ae7","8d6b1bbe32c849dfbd8d68b116b9b977"],
             "groups":[],
             "items":[
                         {"item": "fde8aa16a10540fda16faa15bc4f7753", "value": 50},
                         {"item": "fe0fa1469db1474b99386dc98426d2a7", "value": 10}
                     ]
         },
         dataType:"json",
         success:function(data){
         //请求成功处理
         },
         error:function(){
             //请求出错处理
         }
     });
     ```

   - Note:

3. 根据id暂停任务

   - URL: /api/v1/task/stopTaskById

   - Header: Authorization=[String]

   - Method: `POST`

   - Data Params:

     | 参数    | 必选 | 类型 | 描述   |
     | :------ | :--- | :--- | ------ |
     | task_id | 是   | int  | 任务id |

   - Success Response

     ```json
     {
         "code":0,
         "msg":"暂停任务成功",
     }
     ```

   - Error Code:

   - Note:

4. 根据id启动任务

   - URL: /api/v1/task/startTaskById

   - Header: Authorization=[String]

   - Method: `POST`

   - Date Params:

     | 参数    | 必选 | 类型 | 描述   |
     | :------ | :--- | :--- | ------ |
     | task_id | 是   | int  | 任务id |

   - Success Response

     ```json
     {
         "code":0,
         "msg":"启动任务成功",
     }
     ```

   - Error Code:

   - Note:

5. 任务查询

   - URL: https://ip:port/api/v1/task/searchTask
   - Method: GET
   - Params:

   ```python
   {
   "pagesize": int,
   "pagenum": int,
   "keyword": string // 搜索关键字
   "userdata": object
   }
   ```

   - Successful Response:

   ```python
   {
   "code": int, 0 //成功
   "data": [
       {
           "task_name": string,
           "task_group": string,
           "task_priority": int,
           "alarm_method": int,
           "task_type": int,
           "task_state": int,
       },
       ...,
   ],
   "all_page": int, // 总页码
   "page": int, // 当前页码
   "userdata": object
   }
   ```

   - Error Response:

   ```python
   {
   "code": int, // 错误码，任务查询失败
   "userdata": object
   }
   ```

   - Notes：当没有keyword时默认查询所有

6. 任务删除

   - URL: https://ip:port/api/v1/task/deleteTask
   - Method: PUT
   - Params:

   ```python
   {
   "task_id": string // 任务id
   "userdata": object
   }
   ```

   - Successful Response:

   ```python
   {
   "code": int, 0 //成功
   "userdata": object
   }
   ```

   - Error Response:

     ```python
     {
     "code": int, // 错误码，任务删除失败
     "userdata": object
     }
     ```


