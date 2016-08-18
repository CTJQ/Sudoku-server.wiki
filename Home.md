# API文档

本文档介绍了本服务器的HTTP接口

## 获取题目

 * URI: `/problems`
 * Method: `GET`
 * Query:
    + difficulty: 题目难度，0代表简单，1代表一般，2代表困难，若不指定则随机难度。
 * Response:

   ```
   {
     "msg": "Succeed",
     "data": {
       "pid": 2,
       "content": "123456789456789123789123000......"
     }
   }
   ```
   说明：msg为提示信息，data中pid为题目编号，content为题目，为长度81的由0-9组成的字符串，即第一行从左往右、从上往下81个格子中的数字，0表示待填写的空格。

## 提交成绩

 * URI: `/rankings`
 * Method: `POST`
 * Request:

   ```
   {
     "pid": 2,
     "nickname": "perqin",
     "time": 360
   }
   ```
   说明：pid为之前获得的题目编号，nickname是用户的昵称，只能是数字、字母、下划线，time是完成本题所花的秒数。

 * Response:

   ```
   {
     "msg": "Succeed"
   }
   ```
   说明：msg为提示信息，提示是否提交成功

## 查看排名

 * URI: `/rankings`
 * Method: `GET`
 * Query:
    + `difficulty`: 题目难度，0代表简单，1代表一般，2代表困难，排名分三个难度分别排名。
    + `limit`: 限制，即获取前limit名的信息，不指定则为10。

 * Response:

   ```
   {
     "msg": "Succeed",
     "data": [
       {
         "nickname": "perqin",
         "total_solved": 10,
         "average_time": 333
       },
       ......
   }
   ```
   说明：msg为提示信息，提示是否提交成功。data是长度为limit的数组，每个数组元素是一个对象，其属性nickname为该名次用户的昵称，total_solved是他一共解决的题目数量，average_time是这些题目的平均解题时间。排行榜按照总题数从大到小、平均时间从小到大、总题数优先的顺序排序。
