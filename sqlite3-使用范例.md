
    //创建本地数据库连接,若需要配置本地数据库名称,需要在app.json内的sqlite配置db路径及名称
    var db = sqlite.connect();
    //打印 Database { open: false, filename: 'mysql.db', mode: 6 }
    console.log(db);
    
    //query封装了包含增删改查的功能
    var result = sqlite.query(db, "CREATE TABLE IF NOT EXISTS notes " + "(ts DATETIME, author VARCHAR(255), note TEXT)");
    console.log("弹出结果1:"+JSON.stringify(result));
    var result = sqlite.query(db, "INSERT INTO notes (ts, author, note) " + "VALUES (?, ?, ?);", [new Date(), "张三", "去浪"]);
    console.log("弹出结果2:"+JSON.stringify(result));
    var result = sqlite.query(db, "SELECT * FROM notes");
    console.log("弹出结果3:"+JSON.stringify(result));





    //关闭sqlite数据库连接
    sqlite.close(db);
