## 数据库

1. ==用户表==

（++用户id++，++用户名++，密码，手机，邮箱，角色【0管理员、1专家导师、2普通用户】，创建时间，修改时间）

```
CREATE TABLE `user` (
  `userId` int(11) NOT NULL AUTO_INCREMENT,
  `username` varchar(50) NOT NULL DEFAULT '' COMMENT '用户名',
  `password` varchar(50) NOT NULL DEFAULT '' COMMENT '密码',
  `phone` varchar(50) NOT NULL DEFAULT '' COMMENT '手机',
  `email` varchar(50) NOT NULL DEFAULT '' COMMENT '邮箱',
  `role` int(11) NOT NULL DEFAULT '2' COMMENT '角色【0管理员、1专家导师、2学生】',
  `create_time` datetime NOT NULL DEFAULT '0000-00-00 00:00:00' COMMENT '创建时间',
  `update_time` datetime NOT NULL DEFAULT '0000-00-00 00:00:00' COMMENT '修改时间',
  PRIMARY KEY (`userId`)
) ENGINE=InnoDB AUTO_INCREMENT=4 DEFAULT CHARSET=utf8 COMMENT='用户表';

```


2. ==论文表==

（++论文id++，用户id，论文标识名【唯一】，论文名，论文描述，论文状态【0已通过、1未通过、2待审核】，论文url，创建时间，修改时间）

```
CREATE TABLE `paper` (
  `paperId` int(11) NOT NULL AUTO_INCREMENT,
  `userId` int(11) NOT NULL DEFAULT '0' COMMENT '用户id',
  `paper_name` varchar(50) NOT NULL DEFAULT '' COMMENT '论文名',
  `paper_desc` varchar(255) DEFAULT NULL COMMENT '论文描述',
  `paper_status` int(11) NOT NULL DEFAULT '2' COMMENT '论文状态',
  `paper_url` varchar(255) NOT NULL DEFAULT '' COMMENT '论文地址URL',
  `create_time` datetime NOT NULL DEFAULT '0000-00-00 00:00:00' COMMENT '创建时间',
  `update_time` datetime NOT NULL DEFAULT '0000-00-00 00:00:00' COMMENT '修改时间',
  PRIMARY KEY (`paperId`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='论文表';

```

3. ==审批表==

（++审批id++，论文id，用户id，审批意见，审批结果【0已通过、1未通过】，创建时间，修改时间）

```
CREATE TABLE `read` (
  `readId` int(11) NOT NULL AUTO_INCREMENT,
  `paperId` int(1) NOT NULL DEFAULT '0' COMMENT '论文id',
  `userId` int(11) NOT NULL DEFAULT '0' COMMENT '用户id',
  `read_view` varchar(255) NOT NULL DEFAULT '' COMMENT '审批意见',
  `read_status` int(11) NOT NULL DEFAULT '0' COMMENT '审批结果【0已通过、1未通过】',
  `create_time` datetime NOT NULL DEFAULT '0000-00-00 00:00:00' COMMENT '创建时间',
  `update_time` datetime NOT NULL DEFAULT '0000-00-00 00:00:00' COMMENT '修改时间',
  PRIMARY KEY (`readId`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='审批表';

```

4. ==申请授权信息表==

（申请信息id，用户id，状态【0已通过，1、未通过，2、待审批】，创建时间，审核时间）

```
CREATE TABLE `apply` (
  `applyId` int(11) NOT NULL AUTO_INCREMENT,
  `userId` int(11) NOT NULL DEFAULT '0',
  `apply_status` int(1) NOT NULL DEFAULT '2' COMMENT '审批状态',
  `create_time` datetime NOT NULL DEFAULT '0000-00-00 00:00:00' COMMENT '创建时间',
  `update_time` datetime NOT NULL DEFAULT '0000-00-00 00:00:00' COMMENT '审批时间',
  PRIMARY KEY (`applyId`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='申请授权信息表';

```

5、==功能表== 

（功能id，功能名，父功能id，访问权限，地址路径）


```
CREATE TABLE `function_tb` (
  `functionId` int(11) NOT NULL AUTO_INCREMENT,
  `function_name` varchar(255) NOT NULL DEFAULT '' COMMENT '功能名',
  `parentId` int(11) NOT NULL DEFAULT '0',
  `role` int(11) NOT NULL DEFAULT '0',
  `url` varchar(255) DEFAULT '',
  PRIMARY KEY (`functionId`)
) ENGINE=InnoDB AUTO_INCREMENT=2 DEFAULT CHARSET=utf8 COMMENT='功能表';

```


# 功能
## 前台
### 1、注册
request
http://localhost:8080/bishe/user/register.do
```
String username;
String password;
String phone;
String email;
```
response

```
{
    code:0,
    msg:"注册成功",
    data:null
}
```

```
{
    code:1,
    msg:"用户名已存在",
    data:null
}
```

### 2、登录
request
http://localhost:8080/bishe/user/login.do
```
String username;
String password;
```
response

```
{
    code:0,
    msg:"登录成功",
    data:{用户信息}
}
```

```
{
    code:1,
    msg:"用户名不存在",
    data:null
}
```

```
{
    code:1,
    msg:"密码错误",
    data:null
}
```
### 3、退出登录
request

http://localhost:8080/bishe/user/logout.do
```

```
response

```
{
    code:0;
    msg:"退出成功"
}
```

### 4、修改个人信息
request

http://localhost:8080/bishe/user/update.do
```
Integer userId;
String newPassword;
String phone;
String email;
```
response

```
{
    code:0,
    msg:"修改成功",
}
```
```
{
    code:1,
    msg:"修改失败",
}
```
### 5、获取个人信息
request

http://localhost:8080/bishe/user/info.do

```

```
response

```
{
    code:0,
    data:{
        userId:0,
        username:"xxx",
        ……
        createTime:"yyyy-MM-dd 00:00:00",
        updateTime:"yyyy-MM-dd 00:00:00"
    }
}
```

```
{
    code:1,
    msg:"请先登录"
}
```



### 6、主页
request

http://localhost:8080/bishe/function/home.do

```

```
response

```
{
    code:0,
    data:{
        user:{
            userId:1,
            username:"x",
            ……
        }
        functionVOList:[
            {
                functionId:1,
                functionName:"xxxx",
                parentId:0,
                role:0,
                url:"****",
                functionVOList:[
                    {
                        functionId:5,
                        functionName:"xxxx",
                        parentId:4,
                        role:2,
                        url:"****",
                        functionVOList:[]
                    },
                    {
                        functionId:6,
                        functionName:"xxxx",
                        parentId:1,
                        role:2,
                        url:"****",
                        functionVOList:[]
                    }
                ]
            },
            {
                functionId:2,
                functionName:"xxxx",
                parentId:0,
                role:0,
                url:"****",
                functionVOList:[
                    {
                        functionId:14,
                        functionName:"xxxx",
                        parentId:2,
                        role:1,
                        url:"****",
                        functionVOList:[]
                    }
                ]
            }
        ]
    }
}
```



## 后台
### 1、添加用户
request

http://localhost:8080/bishe/user_manage/add_user.do
```
String username;
String password;
String phone;
String email;
Integer role;
```
response

```
{
    code:0，
    msg:"添加成功"
    data:{
        userId:*,
        username:*.
        ……
    }
}
```

```
{
    code:1，
    msg:"权限不足"
}
```
### 2、删除用户
request

http://localhost:8080/bishe/user_manage/delete_user.do

```
Integer userId;
```
response

```
{
    code:0,
    msg:"删除成功"
}
```

```
{
    code：1,
    msg:"权限不足"
}
```
### 3、用户列表
request

http://localhost:8080/bishe/user_manage/list.do
```

```
response

```
{
    code:0,
    data:{
        userVOList:[
            {
                userId:1,
                username:"xxx",
                password:"xxx",
                ……
                roleDesc:"管理员"
            },
            {
                userId:2,
                username:"xxx",
                password:"xxx",
                ……
                roleDesc:"专家"
            }
        ]
    }
}
```


### 3、用户授权-----待完善【点击-弹窗-确定-修改】
request【1、管理员，2、普通员工】

http://localhost:8080/bishe/user_manage/make_power.do
```
Integer applyId
```
response

```
{
    code:0,
    msg:"授权成功",
    data:"管理员"
}
```

```
{
    code:1,
    msg:"授权失败"
}
```




## 申请权限-前台
### 1、提交授权申请
request

http://localhost:8080/bishe/power/power_up.do
```

```

response

```
{
    code:0,
    msg:"提交成功",
}
```
```
{
    code:1,
    msg:"请先登录",
}
```
### 2、查看个人授权申请列表
request

http://localhost:8080/bishe/power/power_up_list.do

```

```
response

```
{
    code:0;
    data:[
        {
            applyId:1,
            userId:3,
            ……
            createTime:"yyyy-MM-dd 00:00:00"
            updateTime:"yyyy-MM-dd 00:00:00"
        },
        {
            applyId:2,
            userId:3,
            ……
            createTime:"yyyy-MM-dd 00:00:00"
            updateTime:"yyyy-MM-dd 00:00:00"
        }
    ]
}
```

```
{
    code:1,
    msg:"请先登录",
}
```

## 申请权限管理--管理员
request

http://localhost:8080/bishe/power_manager/list.do

```

```
response

```
{
    code:0,
    data:[
        {
            applyId:1,
            userId:3,
            ……
        },
        {
            applyId:2,
            userId:3,
            ……
        }
    ]
}
```

```
{
    code:1,
    msg:"权限不足"
}
```


## 文件上传--前台
### 1、上传文件
request

http://localhost:8080/bishe/paper/upload.do

```
String desc
```

<html>
<!--在这里插入内容-->

    <form enctype="">
        <!-- pdf、doc、docx格式 -->
        <input name="file_upload" id="file_upload" type="file"/>
        <input type="submit" value="上传">
    </form>
</html>

response

```
{
    code: 0,
    msg:"上传成功",
    data: {
        "uri": "e6604558-c0ff-41b9-b6e1-30787a1e3412.pdf",
        "url": "http://**.**.*.***/file/e6604558-c0ff-41b9-b6e1-30787a1e3412.pdf",
        "fileName":"文件.pdf"
    }
}
```

```
{
    code:1,
    msg:"上传失败"
}
```
### 2、查看论文列表
request

http://localhost:8080/bishe/paper/list.do

```

```
response

```
{
    code:0,
    data:[
        {
            paperId:1,
            userId:3,
            ……
            createTime:"yyyy-MM-dd 00:00:00",
            updateTime:"yyyy-MM-dd 00:00:00"
        },
        {
            paperId:2,
            userId:3,
            paperTsatus:2,
            paperTsatusDesc:"待审核",
            ……
            createTime:"yyyy-MM-dd 00:00:00",
            updateTime:"yyyy-MM-dd 00:00:00"
        }
    ]
}
```

```
{
    code:1,
    msg:"请先登录"
}
```

### 3、查看论文信息
request

http://localhost:8080/bishe/paper/one.do

```
Integer paperId
```
response

```
{
    code:0,
    data:{
        paperVO:{
            paperId:1,
            ……
            ……
        }
    }
}
```

```
{
    code:1,
    msg:"请先登录"
}
```



### 4、修改论文-重新上传
request

http://localhost:8080/bishe/paper/update.do

```
Integer paperId
String desc
```

<html>
<!--在这里插入内容-->

    <form enctype="">
        <!-- pdf、doc、docx格式 -->
        <input name="file_upload" id="file_upload" type="file"/>
        <input type="submit" value="上传">
    </form>
</html>

response
```
{
    code: 0,
    msg:"修改成功",
    data: {
        paperVOList:[
            {
                paperVO:{
                    
                },
                paperVO:{
                    
                }
            }
        ]
    }
}
```

```
{
    code:1,
    msg:"上传失败"
}
```
### 5、删除论文
request

http://localhost:8080/bishe/paper/delete.do
```
Integer paperId
Integer userId
```
response

```
{
    code:0,
    msg:"删除成功"
}
```
```
{
    code:1,
    msg:"删除失败"
}
```

## 论文管理--管理员
### 查看论文列表
request

http://localhost:8080/bishe/paper_manage/list.do
```

```
response

```
{
    code:0,
    data:[
        {
            paperId:1,
            userId:3,
            username:"xxx",
            paperTsatus:2,
            paperTsatusDesc:"待审核",
            ……
            createTime:"yyyy-MM-dd 00:00:00",
            updateTime:"yyyy-MM-dd 00:00:00"
        },
        {
            paperId:3,
            userId:2,
            username:"xxx",
            paperTsatus:2,
            paperTsatusDesc:"待审核",
            ……
            createTime:"yyyy-MM-dd 00:00:00",
            updateTime:"yyyy-MM-dd 00:00:00"
        }
    ]
}
```

```
{
    code:1,
    msg:"权限不足"
}
```


### 删除稿件
request

http://localhost:8080/bishe/paper_manage/delete.do
```
Integer paperId
```
response

```
{
    code:0,
    msg:"删除成功"
}
```

```
{
    code:0,
    msg:"删除失败"
}
```

## 论文表--专家
### 1、查看列表
request

http://localhost:8080/bishe/paper_judge/list.do

```

```
response
```
{
    code:0,
    data:[
        {
            paperId:1,
            userId:3,
            paperTsatus:2,
            paperTsatusDesc:"待审核",
            ……
            createTime:"yyyy-MM-dd 00:00:00",
            updateTime:"yyyy-MM-dd 00:00:00"
        },
        {
            paperId:3,
            userId:2,
            paperTsatus:2,
            paperTsatusDesc:"待审核",
            ……
            createTime:"yyyy-MM-dd 00:00:00",
            updateTime:"yyyy-MM-dd 00:00:00"
        }
    ]
}
```

```
{
    code:1,
    msg:"权限不足"
}
```


## 审批表--专家评审

### 1、添加审批信息
request

http://localhost:8080/bishe/read_judge/insert.do

```
Integer paperId
Integer userId
String readView
Integer readStatus
```
response

```
{
    code:0,
    msg:"审批成功",
    data:{
        paperVOList:[
            {
                paperVO
            }
        ]
    }
}
```

```
{
    code:1,
    msg:"请先登录"
}
```

```
{
    code:1,
    msg:"权限不足"
}
```

### 2、查看审批信息列表
request

http://localhost:8080/bishe/read_judge/list.do
```
Integer paperId
```
response

```
{
    code:0,
    data:[
        {
            createTime: "2019-03-26 15:08:23"
            paperId: 18
            paperName: "实习鉴定书和实习协议(1).doc"
            readId: 2
            readStatus: 0
            readStatusDesc: "已通过"
            readView: "还不错，通过"
            updateTime: "2019-03-26 15:08:23"
            userId: 2
            username: "ytb"
        },
        {
            createTime: "2019-03-26 15:08:23"
            paperId: 18
            paperName: "实习鉴定书和实习协议(1).doc"
            readId: 2
            readStatus: 0
            readStatusDesc: "已通过"
            readView: "还不错，通过"
            updateTime: "2019-03-26 15:08:23"
            userId: 2
            username: "ytb"
        }
    ]
}
```

```
{
    code:1,
    msg:"需要登录"
}
```



### 3、查看审批信息
request

http://localhost:8080/bishe/read_judge/see.do

```
Integer readId
```
response
```
{
    code:0,
    data:{
        readId:1,
        paperId:1,
        userId:1,
        readView:"审批意见",
        readStatus:0,
        readStatusDesc:"已通过"
        createTime:"年月日",
        updateTime:"年月日"
    }
}
```

```
{
    code:1,
    msg:"请先登录"
}
```
```
{
    code:1,
    msg:"权限不足"
}
```

### 4、修改评审信息
request

http://localhost:8080/bishe/read_judge/update.do

```
Integer readId
Integer paperId
Integer userId
String readView
Integer readStatus
```
response

```
{
    code:0,
    msg:"修改成功",
    data:{
        readId:1,
        paperId:1,
        userId:1,
        readView:"审批意见",
        readStatus:0,
        readStatusDesc:"已通过"
        createTime:"年月日",
        updateTime:"年月日"
    }
}
```
```
{
    code:1,
    msg:"请先登录"
}
```
```
{
    code:1,
    msg:"权限不足"
}
```
```
{
    code:1,
    msg:"修改失败"
}
```


## 评审信息--前台
### 1、查看审批信息列表
request

http://localhost:8080/bishe/read/list.do
```
Integer paperId
```
response

```
{
    code:0,
    data:[
        {
            readId:1,
            paperId:1,
            userId:1,
            readView:"审批意见",
            readStatus:0,
            readStatusDesc:"已通过"
            createTime:"年月日",
            updateTime:"年月日"
        },
        {
            readId:2,
            paperId:1,
            userId:2,
            readView:"审批意见",
            readStatus:0,
            readStatusDesc:"已通过"
            createTime:"年月日",
            updateTime:"年月日"
        }
    ]
}
```

```
{
    code:1,
    msg:"需要登录"
}
```
### 2、查看审批信息
request

http://localhost:8080/bishe/read/see.do

```
Integer readId
```
response
```
{
    code:0,
    data:{
        readId:1,
        paperId:1,
        userId:1,
        readView:"审批意见",
        readStatus:0,
        readStatusDesc:"已通过"
        createTime:"年月日",
        updateTime:"年月日"
    }
}
```

```
{
    code:1,
    msg:"请先登录"
}
```
```
{
    code:1,
    msg:"权限不足"
}
```