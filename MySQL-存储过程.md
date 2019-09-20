**存储过程：**  官方的定义就一句话：
每个存储的程序都包含一个由 SQL 语句组成的主体，此语句可能是由分号（;）分隔的多个语句组成的复合语句。  

实际使用之后，感觉写存储过程有点像写 windows 或者 linux 的 批处理文件的一样，把一些需要完成的 sql 任务集合 放到一个方法中，下次使用的时候直接调用该方法就行。再结合 sql 流程控制语句能完成一些复杂的业务逻辑操作。

先创建几个 [测试表](https://www.jianshu.com/p/f2c92042f1c6)  : (来源网络)

假设有这样的查询需求  

1. 查询每个老师授课的同学的信息
```
查询张三老师授课的同学的信息。
select a.* from student a join (select s_id from score where c_id=(select c_id from course where t_id=(select t_id from teacher where t_name="张三"))) b on a.s_id=b.s_id;
+------+--------+------------+-------+
| s_id | s_name | s_birth    | s_sex |
+------+--------+------------+-------+
| 01   | 赵雷   | 1990-01-01 | 男    |
| 02   | 钱电   | 1990-12-21 | 男    |
| 03   | 孙风   | 1990-05-20 | 男    |
| 04   | 李云   | 1990-08-06 | 男    |
| 05   | 周梅   | 1991-12-01 | 女    |
| 07   | 郑竹   | 1989-07-01 | 女    |
+------+--------+------------+-------+
正常实现该需求需要为每个老师写这么一个 sql 查询。

放到存储过程可以这样写：

delimiter //
drop procedure if exists pro1;
create procedure pro1(in Vt_name varchar(10))
begin
  select a.* from student a join (select s_id from score where c_id=(select c_id from course where t_id=(select t_id from teacher where t_name=Vt_name))) b on a.s_id=b.s_id;
end; //
delimiter ;

-- Vt_name 定义要传入存储过程 pro1 的变量

调用存储过程 pro1
mysql> call pro1("王五");
+------+--------+------------+-------+
| s_id | s_name | s_birth    | s_sex |
+------+--------+------------+-------+
| 01   | 赵雷   | 1990-01-01 | 男    |
| 02   | 钱电   | 1990-12-21 | 男    |
| 03   | 孙风   | 1990-05-20 | 男    |
| 04   | 李云   | 1990-08-06 | 男    |
| 06   | 吴兰   | 1992-03-01 | 女    |
| 07   | 郑竹   | 1989-07-01 | 女    |
+------+--------+------------+-------+

在服务端代码中就像使用方法一样直接 call 调用该存储过程就可以。
```
2. 查询 任意两个 同学的总成绩，显示分数高的同学的姓名和生日。
```
delimiter //
drop procedure if exists pro2;
create procedure pro2(
    in V1_s_id int,
    in v2_s_id int
)
begin
    declare a int;
    declare b int;
    set a = (select sum(s_score) from score where s_id=V1_s_id);
    set b = (select sum(s_score) from score where s_id=V2_s_id);
    if a>b then
        select s_name,s_birth from student where s_id=V1_s_id;
    else
        select s_name,s_birth from student where s_id=V2_s_id;
    end if;
end; //
delimiter ;

mysql> call pro2(01,02);
+--------+------------+
| s_name | s_birth    |
+--------+------------+
| 赵雷   | 1990-01-01 |
+--------+------------+
```
3. 查询某同学的平均分，平均分如果大于等于 60 分且英语不低于80的，奖励该同学两个英语作业本。
```
delimiter //
drop procedure if exists pro3;
create procedure pro3(in V_s_id int)
begin
    declare avg_score int;
    declare en_score int;
    declare a int default 0;
    set avg_score = (select round(avg(s_score),2) avg_score from score where s_id=V_s_id);
    if avg_score >= 60 then
	    set en_score = (select s_score from score where s_id=V_s_id and c_id=(select c_id from course where c_name="英语"));
	    if en_score >= 80 then
	        while a < 2 do
	            set a=a + 1;
		        select concat_ws(' ',"奖励英语作业本",a) as prize;
	        end while;
	    else 
            select "英语未满80分" warn;
	    end if;
    else
        select "平均分未达60分" warm;
    end if;
end; //
delimiter ;

测试
mysql> call pro3(01);
+-------------------------+
| prize                   |
+-------------------------+
| 奖励英语作业本 1        |
+-------------------------+
1 row in set (0.00 sec)

+-------------------------+
| prize                   |
+-------------------------+
| 奖励英语作业本 2        |
+-------------------------+

mysql> call pro3(05);
+-------------------+
| warn              |
+-------------------+
| 英语未满80分      |
+-------------------+
```
4. 查询某科成绩的最高分、最低分和平均分：以如下形式显示：课程ID，课程name，最高分，最低分，平均分，及格率。
（03英语 60 分及格，01数学 70 及格，02语文 80 及格）
把该课程不及格的同学的姓名，课程名称，分数和代课老师的名字统计出来，错题炒写 2 遍。并把该科的成绩进行排名，显示名次。
```
delimiter //
drop procedure if exists pro4;
create procedure pro4(
    in V_c_id int,
    out flunk varchar(200)
)
begin
    -- declare 定义局部变量
    declare Point_score int;
    declare flunk varchar(200);
	declare flag int default 0;
    declare a int default 0;
    
    -- 添加一个 mysql 游标，遍历 sql 查询结果
    declare flunlk_sname cursor for select b.s_name from score a join student b on a.s_id=b.s_id where s_score<60 and c_id=V_c_id;
    declare continue handler for not found set flag = 1; -- 这不是必须,只是为了处理列表遍历时的报错信息。（错误处理）
    
    -- 设置课程及格分
    case V_c_id
        when 01 then set Point_score=70;
        when 02 then set Point_score=80;
        when 03 then set Point_score=60;
	else
        select "课程不存在" waring;
	end case;
    
    -- 按要求查询数据
    select a.c_id,b.c_name,max(a.s_score) max,min(a.s_score) min,round(avg(a.s_score),2) avg,round((sum(case when a.s_score>Point_score then 1 else 0 end))/(count(s_id)),2)*100 "rate %" from score a join course b on a.c_id=b.c_id group by c_id having a.c_id=V_c_id;
    select b.s_id,c.c_name,a.s_score,d.t_name from score a join student b on a.s_id=b.s_id join course c on a.c_id=c.c_id join teacher d on c.t_id=d.t_id where a.s_score<Point_score and a.c_id=V_c_id; 
    
    -- 游标遍历 sql输出的内容 ，相当于遍列表,字典。
    open flunlk_sname;
    label_01: loop    -- 给 loop 循环添加 leave label
    fetch flunlk_sname into flunk;
        if flag = 1 then
            leave label_01;
	    end if;
    select flunk;
        repeat
            set a=a+1;
            select "炒写次数" sum,a flunk;
            if a=2 then
                set a=0;
	        iterate label_01;    -- 这里 iterate 要重置 loop 循环体,否则 列表中靠后的值会继承靠前的值的计数器。初始化计数器的值。
            end if;
		until a>2
        end repeat;
    end loop;
    close flunlk_sname;  -- 关闭游标
    
    -- 排名
    -- (select @x:=0) d   初始化 x 变量的值
    select @x:=@x+1 as rank,a.s_id,b.s_name,a.s_score from score a left join student b on a.s_id=b.s_id,(select @x:=0) d where a.c_id=01 order by a.s_score desc,a.s_id asc;
end; //
delimiter ;
```
调用 存储过程 pro4
```
mysql> call pro4(01,@flunk);       -- @flunk 变量的作用域是存储过程 begin end 内部                                                                                                                                                           
+------+--------+------+------+-------+--------+
| c_id | c_name | max  | min  | avg   | rate % |
+------+--------+------+------+-------+--------+
| 01   | 语文   |   80 |   31 | 64.50 |  50.00 |
+------+--------+------+------+-------+--------+
1 row in set (0.00 sec)

+------+--------+---------+--------+
| s_id | c_name | s_score | t_name |
+------+--------+---------+--------+
| 04   | 语文   |      50 | 李四   |
| 06   | 语文   |      31 | 李四   |
+------+--------+---------+--------+
3 rows in set (0.00 sec)

+--------+
| flunk  |
+--------+
| 李云   |
+--------+
1 row in set (0.00 sec)

+--------------+-------+
| sum          | flunk |
+--------------+-------+
| 炒写次数     |     1 |
+--------------+-------+
1 row in set (0.00 sec)

+--------------+-------+
| sum          | flunk |
+--------------+-------+
| 炒写次数     |     2 |
+--------------+-------+
1 row in set (0.00 sec)

+--------+
| flunk  |
+--------+
| 吴兰   |
+--------+
1 row in set (0.00 sec)

+--------------+-------+
| sum          | flunk |
+--------------+-------+
| 炒写次数     |     1 |
+--------------+-------+
1 row in set (0.00 sec)

+--------------+-------+
| sum          | flunk |
+--------------+-------+
| 炒写次数     |     2 |
+--------------+-------+
1 row in set (0.00 sec)

+------+--------+---------+
| rank | s_name | s_score |
+------+--------+---------+
|    1 | 赵雷   |      80 |
|    2 | 孙风   |      80 |
|    3 | 周梅   |      76 |
|    4 | 钱电   |      70 |
|    5 | 李云   |      50 |
|    6 | 吴兰   |      31 |
+------+--------+---------+
6 rows in set (0.00 sec)
```
总结：  
1. 可以把一些业务上的逻辑 通过 mysql 的存储过程进行实现，由于这些逻辑操作是在 mysql 服务端完成，业务上直接调用即可。所以对业务来讲存储过程实际上是封装了 sql 逻辑的复杂度。
2. 所有业务端的 sql 请求都可以通过存储过程进行封装。但是最好不应该这么搞，简单的封装反而变得复杂了。
3. mysql 大量使用存储过程实现业务逻辑的操作，并不是很合适，业务逻辑应该由业务端完成，避免数据库和业务逻辑混乱。其次 mysql 服务端完成业务逻辑会增加数据库的负担，数据库只是管好自己的数据就可以了。既然 mysql 提供了这样的功能，也不是不用，应该看实际需求，有必要了使用，尽量避免跟业务逻辑造成混乱。
4. 有网友测试，mysql 的存储过程 跟 oracle 的存储过程相比，性能差太远了，在 oracle 使用存储过程很常见。

