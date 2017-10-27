#redis防并发功能
```javascript

//redis防并发控制  db=redis连接对象 s_num=redis子库编号 key=并发关键字 time=自动删除时间(秒)
function concurrent_check(db,s_num,key,time){
	//选择存储数据库
	if(redisdb.select(db,s_num)== false){
		return false;
	}
	//插入数据
	var ins_key = redisdb.setnx(db,key,key);
	//设置数据存储时间
	var key_time = redisdb.expire(db,key,time);

	if(ins_key == 1){
		return true;
	}
		
	return false;

}

```
