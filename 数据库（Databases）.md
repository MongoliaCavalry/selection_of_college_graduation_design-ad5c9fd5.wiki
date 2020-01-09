# 数据库设计

### 学生登陆表

#### 代码

```sql
create table studentLsandingTable(    id int auto_increment comment '自增ID',    studentsID varchar(10) not null comment '学生ID',    passwordValue int not null comment '密码值',   constraint studentsandingTableL_pk        primary key (id)  )  comment '学生登陆表';  create unique index studentsandingTableL_studentsID_uindex     on studentsandingTableL (studentsID);
```

### 教师登陆表

#### 代码

```sql
create table teachersLandingTable(    id int auto_increment comment '自增ID',    teacherID varchar(10) not null comment '教师编号',    passwordValue int not null comment '密码值',    constraint teacherLandingTable_pk        primary key (id))comment '教师登陆表';create unique index teacherLandingTable_teacherID_uindex    on teacherLandingTable (teacherID);
```

### 管理员登陆表

#### 代码

```sql
create table managerLandingTable(    id int auto_increment comment '自增ID',    managerID varchar(10) not null comment '管理员账号',    passwordValue int not null comment '管理员密码值',    constraint managerLandingTable_pk        primary key (id))comment '管理员登陆表';create unique index managerLandingTable_managerID_uindex    on managerLandingTable (managerID);
```