
import React from "react";
import { observable } from "mobx";
import { observer } from "mobx-react";
import { Button, Input, Table } from "antd";
import Mock from 'mockjs';
import "./userManage.css";

@observer
class userManage extends React.Component {
  @observable tableHeight = 0;// 表格高度
  constructor(props) {
    super(props);
    this.statas = {
      columns: [{
        title: '用户头像',
        dataIndex: 'userImage',
        align: "center",
        width:150,
        // render: text => <a href="javascript:;">{text}</a>,
        render: (text, row, index) => {
          return <a href={row.userImage} target='__black' >
            <img src={row.userImage} className='smallImag' />
          </a >
        }
      }, {
        title: '昵称',
        dataIndex: 'nickName',
        width: 100,
        align: "center"
      }, {
        title: '用户名',
        dataIndex: 'userName',
        width: 100,
        align: "center"
      },{
        title: '性别',
        dataIndex: 'sex',
        align: "center",
        width: 150,
        align: "center"        
      },{
        title: '手机号',
        dataIndex: 'phoneNumber',
        width: 150,
        align: "center"
      },{
        title: '注册时间',
        dataIndex: 'registeredTime',
        width: 150,
        align: "center"
      }],
      data: Mock.mock({
        'list|10-100': [
          {
            'key|+1': 0,
            'userImage|1': ['https://ss0.bdstatic.com/94oJfD_bAAcT8t7mm9GUKT-xh_/timg?image&quality=100&size=b4000_4000&sec=1545051324&di=e87b3dd7c9626ce1781d584b7d800459&src=http://imgsrc.baidu.com/imgad/pic/item/aa64034f78f0f736433a793c0155b319eac413c2.jpg','https://timgsa.baidu.com/timg?image&quality=80&size=b9999_10000&sec=1545061413945&di=da8a8f2416d97003f5fa67fbea22023e&imgtype=0&src=http%3A%2F%2Fdownhdlogo.yy.com%2Fhdlogo%2F640640%2F630%2F630%2F71%2F1000710067%2Fu1000710067JGb2l8C.png'],
            'userName': '@cname',
            'nickName': '@cname',
            'sex|1': ['男', '女'],
            'phoneNumber': '@integer(10000)',
            'registeredTime': '@datetime("yyyy-MM-dd HH:mm:ss")'
          }
        ]
      }).list,
      rowSelecttion: {
        onchange: (selectedRowKeys, selectedRows) => {
          console.log(selectedRows)
        },
        getCheckboxProps: record => ({
          disabled: record.name === 'Disabled User',
          name: record.name
        })
      }
    }
  };

  componentDidMount() {
    this.tableHeight = this.refs.userManage.offsetHeight - 238 - 40 - 50;
  }
  exportDefaultExcel(){

  }
  render() {
    return (
      <div className="userManage" ref="userManage">
        <div className="userManage_title">
          <div className="titles">用户管理</div>
          <div className="information">用户信息</div>
        </div>
        <div className="userManage_search">
          <div className="searchConditions">搜索条件</div>
          <div className="searchConditionsInput">
            <div className="search_input">
                <Input placeholder="输入用户名进行搜索" />
            </div>
            <div className="btn">
                <Button type="primary">确定</Button>
            </div>
          </div>
        </div>
        <div className="userManage_tables">
          <div className="userManageTop">
            <span className='userList'>用户列表</span>
            <span className='export' onClick={() => exportDefaultExcel()}>导出excel</span>
          </div>
          <div className="userManage_tableContent">
            <Table  
              className='table' 
              scroll={{ y: this.tableHeight }}
              bordered
              columns={this.statas.columns} 
              dataSource={this.statas.data} 
              pagination={{
                showSizeChanger: true,
                pageSizeOptions: ['10', '20', '50', '100'],
                showTotal: total => <span>共 {total} 条</span>
              }}
            />
          </div>
        </div>
      </div>
    );
  }
}

export default userManage;




.userManage {
    height: 100%;
    box-sizing: border-box;
    .userManage_title {
        height: 68px;
        margin-bottom: 10px;
        border: 1px solid #eee;

        .titles {
            margin: 10px 20px 6px 20px;
            border-bottom: 2px solid #eee;
        }
        .information {
            font-weight: bold;
            margin-left: 40px;
        }
    }

    .userManage_search {
        height: 100px;
        margin-bottom: 10px;
        border: 1px solid #eee;
        .searchConditions {
            height: 40px;
            line-height: 40px;
            background: #eee;
            text-indent: 20px;
            color: black;
        }

        .searchConditionsInput {
            display: flex;
            flex-direction: row;
            justify-content: space-between;
            align-items: center;
            height: 60px;
            .search_input {
                flex: 9;
                display: inline-block;
                input {
                    width: 16%;
                    margin-left: 20px;
                }
            }
            .btn {
                flex: 1;
                text-align: right;
                margin-right: 20px;
            }
        }
    }

    .userManage_tables {
        .userManageTop {
            height: 40px;
            line-height: 40px;
            background: #eee;

            .userList {
                float: left;
                margin-left: 20px;
            }

            .export {
                float: right;
                margin-right: 20px;
                color: #40a9ff;
                cursor: pointer;
            }
        }
        .userManage_tableContent {
            box-sizing: border-box;
            table {
                height: calc(100% - 50px);
                .smallImag {
                    height: 60px;
                    border-radius: 50%;
                    -webkit-border-radius: 50%;
                    -moz-border-radius: 50%;
                    -ms-border-radius: 50%;
                    -o-border-radius: 50%;
                }
            }
        }
    }
}



order

import React from "react";
import { observable } from "mobx";
import { observer } from "mobx-react";
import { Button, Input, Table, DatePicker } from "antd";
import locale from "antd/lib/date-picker/locale/zh_CN";
import "moment/locale/zh-cn";
import Mock from "mockjs";
import "./orderManageMent.css";
@observer
class OrderManageMent extends React.Component {
  @observable tableHeight = 0; // 表格高度
  state = {
    pagination: {
      showSizeChanger: true,
      pageSizeOptions: ["10", "20", "50", "100"],
      showTotal: total => <span>共 {total} 条</span>,
      defaultCurrent:1,
      defaultPageSize:10      
    },
    columns: [
    //   {
    //     title: "编号",
    //     dataIndex: "numbering",
    //     align: "center",
    //     width: 150,
    //     // render: text => <a href="javascript:;">{text}</a>,
    //     render: (text, row, index) => {
    //       return <span>{index + 1}</span>;
    //     }
    //   },
    //   {
    //     title: "发票类型",
    //     dataIndex: "invoiceType",
    //     width: 100,
    //     align: "center"
    //   },
      {
        title: "订单编号",
        dataIndex: "orderNumber",
        width: 200,
        align: "center"
      },
        {
        title: "用户名",
        dataIndex: "userName",
        width: 150,
        align: "center"
      },
      {
        title: "商品详情",
        dataIndex: "goodDetail",
        align: "center",
        width: 150,
        align: "center"
      },
      {
        title: "数量",
        dataIndex: "count",
        width: 150,
        align: "center"
      },
      {
        title: "合计价格",
        dataIndex: "allPrice",
        width: 150,
        align: "center"
      },
      {
        title: "实付金额",
        dataIndex: "userName",
        width: 150,
        align: "center"
      },
      {
        title: "付款时间",
        dataIndex: "email",
        width: 150,
        align: "center"
      },{
        title: '状态',
        dataIndex: "status",
        width: 150,
        align: "center"
      }
    ],
    data: Mock.mock({
      "list|10-100": [
        {
          "key|+1": 0,
          orderNumber: "@id(5)",
          userName: "@cname",
          invoiceName: "@cname",
          taxNumber: "@id",
          email: "@email",
          goodDetail:'@ctitle',
          count: '@integer(1,10)',
          "allPrice":'@integer(60,1000)',
          "status|1": ['已付款','已使用']
        }
      ]
    }).list,
    rowSelecttion: {
      onchange: (selectedRowKeys, selectedRows) => {
        console.log(selectedRows);
      },
      getCheckboxProps: record => ({
        disabled: record.name === "Disabled User",
        name: record.name
      })
    }
  };

  componentDidMount() {
    this.tableHeight = this.refs.OrderManageMent.offsetHeight - 238 - 40 - 50;
  }
  onStartChange(value, dateString) {
    // console.log('Selected Time: ', value);
    console.log("Formatted Selected start Time: ", dateString);
  }
  onStartChange(value, dateString) {
    // console.log('Selected Time: ', value);
    console.log("Formatted Selected end Time: ", dateString);
  }
  onPageChange(pageNumber) {
    console.log(`页码：${pageNumber.current},每页显示的数据条数：${pageNumber.pageSize}`);
  }
  exportDefaultExcel() {}
  render() {
    return (
      <div className="OrderManageMent" ref="OrderManageMent">
        <div className="OrderManageMent_title">
          <div className="titles">订单管理</div>
          <div className="information">订单列表</div>
        </div>
        <div className="OrderManageMent_search">
          <div className="searchConditions">搜索条件</div>
          <div className="searchConditionsInput">
            <div className="search_input">
              <Input placeholder="输入订单编号" />
              <DatePicker
                showTime
                format="YYYY-MM-DD HH:mm:ss"
                locale={locale}
                placeholder="请选择开始时间"
                onChange={this.onStartChange}
              />
              <DatePicker
                showTime
                format="YYYY-MM-DD HH:mm:ss"
                locale={locale}
                placeholder="请选择结束时间"
                onChange={this.onEndChange}
              />
            </div>
            <div className="btn">
              <Button type="primary">确定</Button>
            </div>
          </div>
        </div>
        <div className="OrderManageMent_tables">
          <div className="OrderManageMentTop">
            <span className="orderList">订单信息</span>
          </div>
          <div className="OrderManageMent_tableContent">
            <Table
              className="table"
              scroll={{ y: this.tableHeight }}
              bordered
              columns={this.state.columns}
              dataSource={this.state.data}
              onChange={this.onPageChange}
              pagination={this.state.pagination}
            />
          </div>
        </div>
      </div>
    );
  }
}

export default OrderManageMent;

.OrderManageMent {
    height: 100%;
    box-sizing: border-box;
    .OrderManageMent_title {
        height: 68px;
        margin-bottom: 10px;
        border: 1px solid #eee;

        .titles {
            margin: 10px 20px 6px 20px;
            border-bottom: 2px solid #eee;
        }
        .information {
            font-weight: bold;
            margin-left: 40px;
        }
    }

    .OrderManageMent_search {
        height: 100px;
        margin-bottom: 10px;
        border: 1px solid #eee;
        .searchConditions {
            height: 40px;
            line-height: 40px;
            background: #eee;
            text-indent: 20px;
            color: black;
        }

        .searchConditionsInput {
            display: flex;
            flex-direction: row;
            justify-content: space-between;
            align-items: center;
            height: 60px;
            .search_input {
                flex: 9;
                display: inline-block;
                .ant-calendar-picker{
                    margin-right:20px;
                }
                input {
                    width: 16%;
                    margin-left: 20px;
                    &.ant-calendar-picker-input.ant-input{
                        width:100%;
                    }
                }
            }
            .btn {
                flex: 1;
                text-align: right;
                margin-right: 20px;
            }
        }
    }

    .OrderManageMent_tables {
        .OrderManageMentTop {
            height: 40px;
            line-height: 40px;
            background: #eee;

            .orderList {
                float: left;
                margin-left: 20px;
                color:black;
            }

            .export {
                float: right;
                margin-right: 20px;
                color: #40a9ff;
                cursor: pointer;
            }
        }
        .OrderManageMent_tableContent {
            box-sizing: border-box;
            table {
                height: calc(100% - 50px);
                .smallImag {
                    height: 60px;
                    border-radius: 50%;
                    -webkit-border-radius: 50%;
                    -moz-border-radius: 50%;
                    -ms-border-radius: 50%;
                    -o-border-radius: 50%;
                }
            }
        }
    }
}



home

import React from "react";
import { observer } from "mobx-react";
import { observable } from "mobx";
import { Menu } from "antd";
import { renderRoutes } from "react-router-config";
import { Link } from "react-router-dom";
import "./home.css";

const SubMenu = Menu.SubMenu;

@observer
class Home extends React.Component {
  @observable.deep states = {
    homeStyle: {
      height: 0
    },
    current: '',
    openKey: ''
  };

  componentWillMount() {
    this.states.homeStyle.height = window.innerHeight;
    let curentRoute = this.props.location.pathname.split('/')[1]; //获取当前的路由
    this.states.current = curentRoute
    if(curentRoute=='useNotice' || curentRoute=='privacy'|| curentRoute=='invoice'){
       this.states.openKey = 'sub1'
    }else if(curentRoute=='userManage' || curentRoute=='themeManage'|| curentRoute=='orderManageMent'|| curentRoute=='invoiceManage'|| curentRoute=='cardManage'|| curentRoute=='orderManageMent'){
      this.states.openKey = 'sub2'
    }else{
      this.states.openKey = 'sub3'      
    }
  }
  menuhandleClick=(e)=>{
    this.states.current =  e.key;
  }
  onOpenChange=(openKeys)=>{
    console.log(openKeys)
  }
  render() {
    return (
      <div className="home" style={Object.assign({}, this.states.homeStyle)}>
        <div className="head">
          <div className="title">
            <h3>xxx管理平台</h3>
          </div>
          <div className="user">admin</div>
          <div className="logout">退出登录</div>
        </div>
        <div className="content">
          <div className="nav">
            <Menu mode="inline" className="nav__menu" onClick={this.menuhandleClick} onOpenChange={this.onOpenChange} selectedKeys={[this.states.current]} defaultOpenKeys={[this.states.openKey]}>
              <SubMenu title="平台信息" key='sub1'>
                <Menu.Item key="useNotice">
                  <Link to="/useNotice">使用须知</Link>
                </Menu.Item>
                <Menu.Item key="privacy">
                  <Link to="/privacy">隐私权条款</Link>
                </Menu.Item>
                <Menu.Item key="invoice">
                  <Link to="/invoice">发票规定</Link>
                </Menu.Item>
              </SubMenu>
              <SubMenu title="管理" key='sub2'>
                <Menu.Item key="userManage">
                  <Link to="/userManage">用户管理</Link>
                </Menu.Item>
                <Menu.Item key="themeManage">
                  <Link to="/themeManage">主题管理</Link>
                </Menu.Item>
                <Menu.Item key="6">商品管理</Menu.Item>
                <Menu.Item key="orderManageMent">
                  <Link to="/orderManageMent">订单管理</Link>
                </Menu.Item>
                <Menu.Item key="invoiceManage">
                  <Link to="/invoiceManage">发票管理</Link>                  
                </Menu.Item>
                <Menu.Item key="cardManage">
                  <Link to="/cardManage">卡券管理</Link>                                    
                </Menu.Item>
              </SubMenu>
              <SubMenu title="设置" key='sub3'>
                <Menu.Item key="10">账户权限</Menu.Item>
              </SubMenu>
            </Menu>
          </div>
          <div className="body">{renderRoutes(this.props.route.childs)}</div>
        </div>
      </div>
    );
  }
}

export default Home;
