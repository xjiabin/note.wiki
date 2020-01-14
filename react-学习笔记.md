## react组件通常是通过`class`实现的，而如果该组件不涉及任何逻辑，只是纯粹的页面展示工作时，可使用普通函数的方式实现
```js
// 1. class 方式
import React, { Component } from 'react'

export default class MyComponent extents Component {
    constructor(prpos) {
        super(props); // 必须super，固定写法
    }
    
    render() {
        return (
            <div></div>
        )
    }
}

// 2. 普通函数方式
function BaseComponent(props) {
    return (
    	<div></div>
    )
}

```

## setState是异步的，有两种使用方式
1. 如果setState改变的属性不需要依赖上一次的state中的属性值时，使用普通方式：
```js
setState({ foo: 'bar' })
```

2. 如果setState改变的属性需要依赖上一次的state中的属性值时，使用函数方式：
```js
setState(prevState=>({ count: prevState.count + 1 }))
```

## react数据绑定与事件处理
react 使用jsx语法将html与js结合在一起，可以在html代码中使用js代码（js代码必须使用`{}`包裹起来）
```js

// 数据绑定
export default class C1 extends Component {
    constructor(props) {
        super(props);

        this.state = {
            someProps: 'some props'
        }
    }

    render() {
        const foo = 'bar'

        return (
            <div>
                <p>使用状态（该状态必须在constructor的state中定义）：{this.state.someProps}</p>
                <p>使用js变量：{foo}</p>
            </div>
        )
    }
}

// 事件处理 有3种使用方式
export default class C2 extends Component {
    constructor(props) {
        super(props)
        this.state = {
            input: ''
        }
        
        // 1. 在constructor中绑定上下文
        this.onClickHandler1 = this.onClickHandler1.bind(this)
    }

    onClickHandler1 () {
        console.log(this); // => class C2
    }

    // 2. 使用箭头函数自动绑定上下文（这种方式比较灵活，推荐使用）
    onClickHandler2 = () => {
        console.log(this); // => class C2
    }

    // 3. 可用普通函数方式，也可使用箭头函数方式
    textChange(e) {
        this.setState({
            input: e.target.value
        })
    }

    render() {
        return (
            <div>
                <p>
                    react事件处理方式
                    1. 普通方式：<button onClick={this.onClickHandler1}>按钮1</button>
                    2. 箭头函数方式：<button onClick={this.onClickHandler2}>按钮2</button>
                    3. 可传参的方式：<input type="text" onChange={e => this.textChange(e)} />
                </p>
            </div>
        )
    }
}
```

==**react中没有双向数据绑定，只能通过onChange来改变属性**==



## react 组件交互：`props`

组件的两种形式：`class`，`function`

1. 父组件传值给子组件：

```js
export default class Father extends Component {
    constructor(props) {
        super(props);

        this.state = {
            cart: []
        }
    }

    render() {
        return (
            <div>
                <Child cart={this.state.cart} />
            </div>
        )
    }
}

// 子组件不涉及逻辑处理，直接使用函数形式
function Child(props) {
    // 列表渲染：需要将js语法转为jsx语法
    const cart = props.cart.map(c => (
        // 必须填写key，作用与vue一致
        <li key={c.id}>
            {c.name} {c.price * c.count}
        </li>
    ))

    return (
        <div>
            <ul>{cart}</ul>
        </div>
    )
}

```

2. 子组件传值给父组件，状态提升：通过父组件传递进去的回调函数传值

```js
export default class Father extends Component {
    constructor(props) {
        super(props);

        this.state = {
            cart: []
        }
    }

    // 数量 +1
    addCount = item => {}

    // 数量 -1
    minusCount = item => {}

    render() {
        return (
            <div>
                <Child cart={this.state.cart} />
            </div>
        )
    }
}

// 子组件不涉及逻辑处理，直接使用函数形式
function Child(props) {
    // 列表渲染：需要将js语法转为jsx语法
    const cart = props.cart.map(c => (
        // 必须填写key，作用与vue一致
        <li key={c.id}>
            {c.name} {c.price * c.count}
            <p>
                <span onClick={props.addCount}>+1</span>
                <span onClick={props.minusCount}>-1</span>
            </p>
        </li>
    ))

    return (
        <div>
            <ul>{cart}</ul>
        </div>
    )
}

```

## react中检测数据变化的根据是该属性的引用地址是否发生改变，言外之意就是说，如果是数组/对象等引用类型的数据，需要使用新的引用地址替换旧的地址，render方法才会执行，从而更新页面

```js
export default class Father extends Component {
    constructor(props) {
        super(props);

        this.state = {
            cart: []
        }
    }

    // 数量 +1
    addCount = item => {
        // 需要复制一份新的cart数据
        const newCart = [ ...this.state.cart ];

        const idx = newCart.findIndex(c => c.id === item.id);
        const item = newCart[idx];

        if (item) {
            // 为确保数据更新之后页面视图也会更新，此处直接删除掉该数据，然后在删除的地方再加入一条新数据
            newCart.splice(idx, 1, { ...item, count: item.count + 1 });
        } else {
            newCart.push(item)
        }

        // 保存到状态
        this.setState({
            cart: newCart
        })
    }

    // 数量 -1
    minusCount = item => {}

    render() {
        return (
            <div>
                <Child cart={this.state.cart} />
            </div>
        )
    }
}

// 子组件不涉及逻辑处理，直接使用函数形式
function Child(props) {
    // 列表渲染：需要将js语法转为jsx语法
    const cart = props.cart.map(c => (
        // 必须填写key，作用与vue一致
        <li key={c.id}>
            {c.name} {c.price * c.count}
            <p>
                <span onClick={props.addCount}>+1</span>
                <span onClick={props.minusCount}>-1</span>
            </p>
        </li>
    ))

    return (
        <div>
            <ul>{cart}</ul>
        </div>
    )
}
```

## React组件化

### 使用antd组件库

#### 引入 antd

`yarn add antd`

修改`src/App.js`,引入antd的按钮文件

```js
import React from 'react';
import Button from 'antd/es/button';
import './App.css';

const App = () => (
  <div className="App">
    <Button type="primary">Button</Button>
  </div>
);

export default App;
```

修改 `src/App.css`，在文件顶部引入 antd/dist/antd.css。

```css
@import '~antd/dist/antd.css';

.App {
  text-align: center;
}
```

#### 高级配置
对 create-react-app 的默认配置进行自定义

1. 使用 react-app-rewired。

引入 react-app-rewired 并修改 package.json 里的启动配置

`yarn add react-app-rewired customize-cra`

```json
/* package.json */
"scripts": {
-   "start": "react-scripts start",
+   "start": "react-app-rewired start",
-   "build": "react-scripts build",
+   "build": "react-app-rewired build",
-   "test": "react-scripts test",
+   "test": "react-app-rewired test",
}
```

然后在项目根目录创建一个 config-overrides.js 用于修改默认配置。

```js
const { injectBabelPlugin } = require('react-app-rewired');

module.exports = function override (config, env) {
    // antd 的按需加载
    config = injectBabelPlugin([
        'import', { libraryName: 'antd', libraryDirectory: 'es', style: 'css' }
    ], config)

    return config
}
```

2. 使用 babel-plugin-import
babel-plugin-import 是一个用于按需加载组件代码和样式的 babel 插件

`yarn add babel-plugin-import`

```js
const { override, fixBabelImports } = require('customize-cra');

module.exports = override(
    // antd 的按需加载
    fixBabelImports('import', {
        libraryName: 'antd',
        libraryDirectory: 'es',
        style: 'css'
    })
)
```

然后移除前面在 src/App.css 里全量添加的 @import '~antd/dist/antd.css'; 样式代码，并且按下面的格式引入模块。
```js
// src/App.js
import React, { Component } from 'react';
import { Button } from 'antd';
import './App.css';

class App extends Component {
render() {
    return (
    <div className="App">
        <Button type="primary">Button</Button>
    </div>
    );
}
}

export default App;
```

### 容器组件 VS 展示组件

基本原则：
- 容器组件负责数据获取（必须为`class 组件`：带有浓重的业务逻辑，比如接收处理数据，发送ajax请求，甚至可能会有状态。）
- 展示组件负责根据props显示信息（`function 组件` / `class 组件`：只管展示数据）

> 尽可能拆分组件，尽量多出现一些展示型组件，这样可以大大提高组件的复用性

优势：
1. 如何工作喝如何展示分离
2. 重用性高
3. 更高的可用性
4. 更易于测试

```js
import React, { Component } from 'react'

export default class CommentList extends Component {
    constructor(props) {
        super(props);

        this.state = {
            comments: []
        };
    }

    componentDidMount() {
        setTimeout(() => {
            this.setState({
                comments: [
                    { body: 'react is very good', author: 'fecebox' },
                    { body: 'vue is very good', author: 'youyuxi' }
                ]
            })
        }, 1500);
    }

    render() {
        return (
            <div>
                {this.state.comments.map((c, i) => (
                    <Comment key={i} data={c}></Comment>
                ))}
            </div>
        )
    }
}

function Comment(props) {
    return (
        <div>
            <p>{props.data.body}</p>
            <p>----{props.data.author}</p>
        </div>
    )
}

```

轮询服务器，数据没有改变时，会产生不必要的资源浪费（render以及diff算法对比数据产生的资源浪费）

```js
setInterval(() => {
    this.setState({
        comments: [
            { body: 'react is very good', author: 'fecebox' },
            { body: 'vue is very good', author: 'youyuxi' }
        ]
    })
}, 1500);
```

针对上述问题，可以使用生命周期`shouldComponentUpdate`优化

但是有了生命周期，普通的`function`组件就无法使用了，需要换一种写法`class`

```js
class Comment extends Component {

    /**
     * shouldComponentUpdate 在初次渲染是不会执行的
     */
    shouldComponentUpdate(nextProps) {
        if (
            nextProps.data.body === this.props.data.body &&
            nextProps.data.author === this.props.data.author
        ) {
            return false;
        }
        return true;
    }
    render() {
        console.log('render'); // data中有几条数据，就render几次
        return (
            <div>
                <p>{this.props.data.body}</p>
                <p>----{this.props.data.author}</p>
            </div>
        )
    }
}
```

改动之后代码看起来很繁琐，可以使用`pureComponent`替换`Component`进行优化

#### pureComponent 纯组建，定制了 shouldComponentUpdate 后的Component（浅比较）
缺点是必须使用 class 形式
```js
class Comp extends React.PureComponent { } 
```

```js
<Comment key={i} body={c.body} author={c.author}></Comment>
```

```js
import React { Component, pureComponent } from 'react';

class Comment extends PureComponent {

    // shouldComponentUpdate(nextProps) {
    //     if (
    //         nextProps.data.body === this.props.data.body &&
    //         nextProps.data.author === this.props.data.author
    //     ) {
    //         return false;
    //     }
    //     return true;
    // }
    render() {
        console.log('render');
        return (
            <div>
                <p>{this.props.body}</p>
                <p>----{this.props.author}</p>
            </div>
        )
    }
}
```

但是pureComponent里实现的是浅比较，想要使用它，就必须注意两个原则：
1. 确保数据类型是值类型
2. 如果是引用类型，确保地址不变，同时不应当有深层次的数据变化

```js
// 在当前例子中，可以解套传值
<Comment key={i} {...c}></Comment>

class Comment extends PureComponent {
    render() {
        console.log('render');
        return (
            <div>
                <p>{this.props.body}</p>
                <p>{this.props.author}</p>
            </div>
        )
    }
}
```

函数式方式：使用React.memo()
```js
const Comment = React.memo(({ body, author }) => {
    console.log('render');
    return (
        <div>
            <p>{body}</p>
            <p>----{author}</p>
        </div>
    )
})

```
memo 只是让函数组件拥有 pureComponent 的功能

### 尽可能使用组件复用，而不是使用组件继承
我们在扩展功能的时候，使用复合组件的方式，可以让你有足够敏捷的方式去定义你的自定义组件的外观和行为，而且这是一个明确的安全的方式。

如果你有公用的非UI的逻辑，你可以把它抽取成 js 模块

```js
import React, { Component } from 'react'

// Dialog
const Dialog = (props) => {
    return (
        <div style={ props.style ? {...props.style} : {} }>
            {/* 等效vue中的匿名插槽 */}
            {props.children}

            {/* 等效vue中的具名插槽 */}
            <div className="footer">{props.footer}</div>
        </div>
    );
}

// 扩展使用
const WelcomeDialog = () => {
    function confirm(e) {
        alert('react 确实好')
    }
    const confirmBtn = <button onClick={(e)=>confirm(e)}>button</button>
    return (
        <Dialog style={{ color: "green", width: "400px", height: "300px", border: "5px solid red" }} footer={confirmBtn}>
            <h1>welcome react</h1>
            <p>this is a welcomeDialog</p>
        </Dialog>
    )
}

export default class Composition extends Component {
    render() {
        return (
            <div>
                <WelcomeDialog />
            </div>
        )
    }
}

```

#### props.children 是什么？
> 答：**是任意合法的 js 表达式，包括函数**

> 让嵌套的内容可以访问到父组件的数据

> 原理跟 context 一样的

比如：
```js
const api = {
    getUser: () => ({ name: 'jelly', age: 20 })
}
function Fetcher(props) {
    let user = api[props.name]();
    return props.children(user)
}


// ...
<Fetcher name="getUser">
    {(user) => (<p>{user.name}-{user.age}</p>)}
</Fetcher>
// ...
```

#### children是否可以修改 —— 不可修改
1. 可以根据children进行操作，返回新的children

**React.Children提供了若干操作嵌套内容的帮助方法**
```js
// 筛选出P标签
function FilterP (props) {
    return (
        <div>
            {React.Children.map(props.children, child => {
                console.log(child); // vdom
                if (child.type !== 'p') return;
                return child;
            })}
        </div>
    )
}

// 操作children
<FilterP>
    <h2>vue 不错</h2>
    <p>vue 不错</p>
    <h2>react 也不错</h2>
    <p>react 也不错</p>
</FilterP>
```
h2标签就会被过滤掉，只显示P标签

2. 扩展标签的属性

无法在现有的children中进行属性扩展操作
`TypeError: Cannot add property name, object is not extensible`

```js
function RadioGrop (props) {
    return (
        <div>
            {React.Children.map(props.children, child => {
                return React.cloneElement(child, { name: props.name })
            })}
        </div>
    )
}
            // es6特性，解构出 props 中children字段, 其他的放在rest对象中
function Radio ({children, ...rest}) {
    return (
        <label>
            <input type="radio" {...rest} />{children}
        </label>
    )
}


<RadioGrop name="mvvm">
    <Radio value="vue" className="radio">Vue</Radio>
    <Radio value="React" className="radio">React</Radio>
    <Radio value="angular" className="radio">angular</Radio>
</RadioGrop>
```


### 保证组件功能的单一性
对功能、逻辑扩展的时候，HOC(高阶组件)是不二是选择

### 高阶组件
> 高阶组件就是一个函数，它接收一个组件，然后返回一个全新的组件（由传入的组件加工而来）。

提高组件复用率，首先想到的就是抽离相同逻辑，在react里就有了 HOC(High-Order Component) 的概念

高阶组件也是一个组件，但它返回另一个组件，产生新的组件可以对属性进行包装，也可以重写部分生命周期

如：
```js
// 高阶组件。接收一个组件，返回一个新的组件
const packComponent = (Component) => {
    const newComponent = (props) => {
        return <Component {...props} name="经过React包装过的高阶组件" />
    }
    return newComponent;
}
```
上面packComponent组件其实就是代理了Component，只是多传了一个name属性

- 甚至是可以重写组件的生命周期
```js
import React, { Component } from 'react'

function Com1(props) {
    return (
        <div>{props.stage} - {props.name}</div>
    )
}

const withName = (Comp) => {
    // 可以重写生命周期
    class newComponent extends Component {
        constructor(props) {
            super(props);
            this.state = {
                name: '---'
            }
        }
        componentDidMount() {
            console.log('do something');
            this.setState({ name: '高阶组件的使用' })
        }
        render() {
            return (
                <Comp {...this.props} name={this.state.name} />
            )
        }
    }

    return newComponent
}
export default withName(Com1);
```

### 高阶链式调用
```js
const withLog = Comp => {
    console.log('withLog 渲染了');
    return props => <Comp {...props} />
}
export default withLog(withName(Com1));
```

### 高阶组件装饰器写法
`export default withLog(withName(Com1));`
链式写法略显单挑，逻辑比较绕，ES7中有一个优秀的语法——装饰器，专门用来处理这种问题

#### 安装babel插件
babel >= 7.x
`npm install --save-dev @babel/plugin-proposal-decorators`

babel @6.x
`npm install --save-dev babel-plugin-transform-decorators-legacy`

```js
const { injectBabelPlugin } = require('react-app-rewired');

module.exports = function override(config, env) {
    // antd 的按需加载
    config = injectBabelPlugin([
        'import', { libraryName: 'antd', libraryDirectory: 'es', style: 'css' }
    ], config)

    // 添加装饰器能力
    config = injectBabelPlugin([
        '@babel/plugin-proposal-decorators', { 'legacy': true } // 将代码转化为传统代码
    ], config)
    return config
}
```

或者

```js
const { override, fixBabelImports, addDecoratorsLegacy } = require('customize-cra');

module.exports = override(
    // antd 的按需加载
    fixBabelImports('import', {
        libraryName: 'antd',
        libraryDirectory: 'es',
        style: 'css'
    }),

    // 开启装饰器babel插件功能
    addDecoratorsLegacy()
)
```

改造链式调用的写法

```js
@withName
@withLog
function Com1(props) {
    return (
        <div>{props.stage} - {props.name}</div>
    )
}

// 直接导出 Com1
export default Com1;
```

如果想使用装饰器，就必须是一个 class
```t
./src/components/Hoc.js
Syntax error: Leading decorators must be attached to a class declaration (5:1)

  3 | @withName
  4 | @withLog
> 5 | function Com1(props) {
    | ^
  6 |     return (
  7 |         <div>{props.stage} - {props.name}</div>
  8 |     )
```

```js
@withName
@withLog
class Com1 extends Component {
    render() {
        return (
            <div>{this.props.stage} - {this.props.name}</div>
        )
    }
}
```
*需要注意的是：withName和withLog两个函数必须在 Com1 之前声明，因为此处不是使用 function 的方式声明的，不会声明提前*

### context 上下文
vue中的 `Provide&inject`模式的来源——context

这种模式下有两个角色，一个是`Provide`，一个是`Consumer`。
`Provide`在外层的组件，内部需要数据的，就用`Consumer`来获取

#### 老版本的 context
1. getChildContext用来返回数据
2. 定义childContextTypes声明

#### 新版本上下文
```js
const Context = React.createContext();
const Provider = Context.Provider;
const Consumer = Context.Consumer;

const store = {
    name: 'context 上下文',
    sayHi() {
        console.log(this.name);
    }
}

export default class ContextSample extends Component {
    render() {
        return (
            // value 是固定的
            <Provider value={store}> 
                <Consumer>
                    {
                        value => (
                            <div>
                                <div>{value.name}</div>
                                <button onClick={() => value.sayHi()}>按钮</button>
                            </div>
                        )
                    }
                </Consumer>
            </Provider>
        )
    }
}
```

#### 使用高阶组件的装饰器语法
上述代码写起来繁琐，很容易出错。所以我们使用装饰器来改造它

```js

const withProvider = Comp => (
    props => (
        <Provider value={store}>
            <Comp {...props} />
        </Provider>
    )
)

const withComsumer = Comp => (
    props => (
        <Consumer>
            {value => <Comp {...props} value={value} />}
        </Consumer>
    )
)

// 在 Inner 外层套一个 Comsumer
@withComsumer
class Inner extends Component {
    render() {
        return (
            <div>
                {this.props.value.name}
                <button onClick={() => this.props.value.sayHi()}>sayHi</button>
            </div>
        )
    }
}

// 在 ContextSample 外层套一个 Provider
@withProvider
class ContextSample extends Component {
    render() {
        return (
            <div>
                <Inner></Inner>
            </div>
        )
    }
}

export default ContextSample;
```

### 模拟Antd自定义Form表单组件

#### FormSample
首先创建一个普通的 `FormSample` 组件

```js
class FormSample extends Component {
    render() {
        const { getFieldDecorator } = this.props;
        return (
            <div>
                <input type="text" />
                <input type="password" />
                <button>登录</button>
            </div>
        )
    }
}
```

为了给 `input` 等标签添加“规则”“事件”等，我们需要扩展`FormSample`组件

```js
class FormSample extends Component {
    render() {
        const { getFieldDecorator } = this.props;
        return (
            <div>
                {
                    getFieldDecorator('uname', {
                        rules: [{required: true, message: '请输入用户名'}]
                    })(<input type="text" />)
                }
                {
                    getFieldDecorator('pwd', {
                        rules: [{required: true, message: '请输入密码'}]
                    })(<input type="password" />)
                }
                <button>登录</button>
            </div>
        )
    }
}
```
`getFieldDecorator` 由上级组件通过 props 传入

所以我们需要定义一个上级组件

#### FormCreate 组件

创建一个高阶组件，用来包装并扩展 FormSample

```js
function FormCreate (Comp) {
    return class extends React.Component {
        constructor(props) {
            super(props);
        }
        render() {
            return (
                <Comp
                    {...this.props} // 原有的属性不能丢。
                />
            )
        }
    }
}
```

由FormSample组件可见：`getFieldDecorator`接收两个参数，一个是字段id，另一个是该字段的选项。然后返回一个函数，该函数接收一个 标签/组件。

```js
function FormCreate (Comp) {
    return class extends React.Component {
        constructor(props) {
            super(props);

            this.options = {}; // 保存各个字段的选项配置
            this.state = {}; // 保存各个字段的值
        }
        getFieldDecorator = (filed, options) => {
            this.options[field] = options; // 保存选项

            return (fieldElem) => {
                return React.cloneElement(fieldElem, {
                    name: field,
                    value: this.state[field],
                    onChange: this.handleChange
                })
            }
        }
        handleChange = e => {
            let { name, value } = e.target;
            this.setState({
                [name]: value
            })
        }
        render() {
            return (
                <Comp
                    {...this.props} // 原有的属性不能丢。
                    getFieldDecorator={this.getFieldDecorator}
                />
            )
        }
    }
}
```

- 使用 `React.cloneElement()`而不直接返回 `fieldElem` 的原因：
> 1. 在React中，无法对原有的属性进行操作，比如：`fieldElem.value=xxx`，这样是不行的。
> 2. 为了扩展包装的组件，给组件添加属性，事件等...

- input 元素的 onchange 事件，为什么要提取到 FormCreate 组件中？
```js
onChange: this.handleChange
```
> 目的是把所有表单控件的数据控制一下，避免当组件发生变化，以及组件之间的来回通信时操作起来麻烦，这样可以直接持有下面层级组件的变化，同时对于低层级的组件来说，他们不用考虑什么事，只管运转，数据的变化交给父组件来做。这也是 react 组件化的思想，低层级的组件尽量让它成为傻瓜型组件，只管显示.

#### 表单项校验
在表单项值变化时做校验

FormCreate
```js
handleChange = (e) => {
    let { name, value } = e.target;
    this.setState({
        [name]: value
    }, () => {
        this.validateField(name)
    })
}

validateField = (field) => {
    let descriptor = { [field]: this.options[field].rules };
    let validator = new schema(descriptor);
    return validator.validate({ [field]: this.state[field] })
        .then(res => {
            this.setState({
                [`${field}ErrorMessage`]: ''
            });
            return Promise.resolve(true);
        }).catch(({ errors }) => {
            this.setState({
                [`${field}ErrorMessage`]: errors[0].message
            });
            return Promise.resolve(false);
        });
}

```

#### 提交表单时，做全局校验

FormCreate
```js
// 校验所有字段
validate = async (cb) => {
    let task = Object.keys(this.options).map(field => this.validateField(field));

    let result = await Promise.all(task);
    let isValite = result.every(i => i === true);

    // 回调函数兼容写法
    cb && cb(isValite);
    return isValite;
}
```

FormSample
```js
onSubmit = async () => {
    let validateResult = await this.props.validate();
    if (validateResult) {
        console.log('校验成功');
    } else {
        console.log('校验失败');
    }
}
```

#### 增加Input和FormItem组件
为了更好的用户体验，创建一个FormItem，显示错误信息
```js
class FormItem extends Component {
    render() {
        return (
            <div className="form-item">
                {/* 展示子组件 */}
                {this.props.children}

                {/* 显示错误信息 */}
                {this.props.validateStatus === 'error' && (
                    <span style={{ color: 'red' }}>{this.props.help}</span>
                )}
            </div>
        )
    }
}
```

为了更好的UI显示，新增控件前面的图标
```js
class Input extends Component {
    render() {
        return (
            <div>
                {/* 前缀图标 */}
                {this.props.prefix}

                <input {...this.props} />
            </div>
        )
    }
}
```

使用
```js
@FormCreate
class FormSample extends Component {
    onSubmit = async () => {
        let validateResult = await this.props.validate();
        if (validateResult) {
            console.log('校验成功');
        } else {
            console.log('校验失败');
        }
    }
    render() {
        const { getFieldDecorator, isFieldTouch, getFieldError } = this.props;

        const userNameError = isFieldTouch('uname') && getFieldError('uname');
        const passwordError = isFieldTouch('pwd') && getFieldError('pwd');
        return (
            <div>
                <FormItem
                    validateStatus={userNameError ? 'error' : ''}
                    help={userNameError || ''}
                >
                    {
                        getFieldDecorator('uname', {
                            rules: [{ required: true, message: '请输入用户名' }]
                        })(<Input type="text" placeholder="用户名" />)
                    }
                </FormItem>
                <FormItem
                    validateStatus={passwordError ? 'error' : ''}
                    help={passwordError || ''}
                >
                    {
                        getFieldDecorator('pwd', {
                            rules: [{ required: true, message: '请输入密码' }]
                        })(<Input type="password" placeholder="密码" />)
                    }
                </FormItem>
                <div>
                    <button onClick={this.onSubmit}>登录</button>
                </div>
            </div>
        )
    }
}
```

## redux && react-redux

### redux 上手

`React Components`(state) -> `Action Creators`(dispatch(action)) -> `Store`(ProviousState, action) -> `reducers`newState -> `Store` -> `React Components`

> 组件使用state，在组件中派发一个dispatch动作，通知给Store，但是Store不会更改，会告诉Reducers去修改，然后传递一个修改后的state给Store，Store再通知组件去更新。

1. 安装：`npm install redux --save`

2. redux中的角色

  + store: 状态载体，访问状态、提交状态更新、监听状态变更
  + Reducer: 状态更新具体执行者，纯函数
  + Action: 存放数据的对象，即消息载体，只能被别人操作，自己不能进行任何操作

3. redux 基本使用

store.js

```js
import { createStore } from 'redux'

// reducer 状态修改具体执行者
// state可以是任意类型任意值；此例创建一个计数器的Reducer所以默认为0，数值类型
const countReducer = (state = 0, action) => {

    // 标准写法是写一个siwtch，判断action.type的值做对应操作
    switch (action.type) {
        case 'add':
            return state + 1;
        case 'minus':
            return state + 1;
        default:
            return state;
    }
}
```

- 通过 `.getState()` 获取 state 值

ReduxTest.js
```js
import React, { Component } from 'react'
import store from '../store/store'

export default class ReduxTest extends Component {
    render() {
        return (
            <div>
                {store.getState()}
            </div>
        )
    }
}
```

- 通过 `.dispatch()` 修改 state 值

dispatch 接收一个对象，该对象是 修改的命令，以及要传递的参数
```js
<button onClick={() => store.dispatch({type: 'add'})}>+</button>
<button onClick={() => store.dispatch({type: 'minus'})}>-</button>
```

- 最简单的使用方式

index.js

```js
import store from 'redux'

// store 的订阅函数: 当store变化时，执行里面的回调函数
store.subscribe(() => {
    // 这里需要做的就是重新渲染组件
    ReactDOM.render(<ReduxTest />, document.querySelector('#root'))
})
```

### react-redux 的使用

1. 安装：`npm install react-redux --save`

2. 使用

index.js
```js
import {Provider} from 'react-redux'
ReactDOM.render(
    // Provider 包装，传入一个 store 即可
    <Provider store={store}>
        <ReduxTest />,
    </Provider>
    document.querySelector('#root')
)
```

在组件中，直接把它当成属性使用即可
**使用 connect 包装需要使用 store 的组件，将state注入到组件中**

ReduxTest.js
```js
// 使用高阶组件(connect)包装需要使用 store 的组件，将state注入到组件中
import { connect } from 'react-redux'

class ReduxTest extends Component {
    render() {
        return (
            <div>
                <p>{this.props.num}</p>
                <div>
                    <button onClick={() => this.props.add() }>+</button>
                    <button onClick={() => this.props.minus() }>-</button>
                </div>
            </div>
        )
    }
}

// mapStateToProps() in Connect(ReduxTest) must return a plain object. Instead received 1.
const mapStateToProps = state => ({ num: state.num })

const mapDispatchToProps = dispatch => ({
    add: () => dispatch({ type: 'add' }),
    minus: () => dispatch({ type: 'minus' })
})

// connect 是一个工厂函数，返回一个高阶组件
// `connect([mapStateToProps], [mapDispatchToProps], [mergeProps], [options])`
export default connect(
    mapStateToProps,
    mapDispatchToProps
)(ReduxTest)
```

connect()接收四个参数，它们分别是mapStateToProps，mapDispatchToProps，mergeProps和options

### redux 中间件
利用redux中间件机制可以在实际action响应之前执行其他额外的业务逻辑.

> Action => Middlewares(中间件，先注册的先执行) => Store(Reducer) => UI

redux-thunk  redux-logger，利用它们可以实现异步任务和日志记录

1. 安装
`npm install redux-thunk redux-logger -S`

2. 使用中间件
store.js
```js
// 从redux中引入 applyMiddleware: 应用中间件
import { createStore, applyMiddleware } from 'redux'
import logger from 'redux-logger'
import thunk from 'redux-thunk'

// 动作执行者
const countReducer = (state=0, action) => {
    // ...
}

export default createStore(countReducer, applyMiddleware(logger))
```

使用 redux-thunk，ReduxTest.js
```js
// dispatch映射
const mapDispatchToProps = dispatch => ({
    // ...
    asyncAdd: () => {
        setTimeout(() => {
            dispatch({ type: 'add' })
        }, 1000);
    }
})

<div>
    <button onClick={() => this.props.asyncAdd()}>同步+</button>
    <button onClick={() => this.props.minus()}>同步-</button>
</div>
```

**mapDispatchToProps 另一种写法**
```js
const mapDispatchToProps = {
    add: () => ({type: 'add'}),
    minus: () => ({type: 'minus'}),
    asyncAdd: () => dispatch => {
        setTimeout(() => {
            dispatch({ type: 'add' })
        }, 2000);
    }
}
```

### 重构 redux
将counterReucer 相关的全部抽离到 `counterReducer.js` 文件中

```js
// reducer 状态修改具体执行者
export default (state = { num: 1 }, action) => {
    switch (action.type) {
        case 'add':
            return {
                ...state,
                num: state.num + 1
            };
        case 'minus':
            return {
                ...state,
                num: state.num - 1
            };
        default:
            return state;
    }
}

/* ActionCreater 动作创建者 */
function add() {
    return { type: 'add' }
}
function minus() {
    return { type: 'minus' }
}
function asyncAdd() {
    return (dispatch, getState) => {
        console.log(getState()); // 当前状态
        setTimeout(() => {
            dispatch({ type: 'add' })
        }, 2000);
    }
}
/* ActionCreater end */

export {
    add, minus, asyncAdd
}
```

重命名 store.js -> index.js
```js
import { createStore, applyMiddleware } from 'redux'
import logger from 'redux-logger';
import thunk from 'redux-thunk';

// 引入counterReducer
import counterReducer from './modules/counterReducer'

export default createStore(counterReducer, applyMiddleware(logger, thunk))
```

ReduxTest.js
```js
import { add, minus, asyncAdd } from '../store/modules/counterReducer'

// dispatch映射
const mapDispatchToProps = {
    add, minus, asyncAdd
}
```

### 使用 conbineReducers 组合多个 reducer , 实现模块化

```js
import { createStore, applyMiddleware, combineReducers } from 'redux'
export default createStore(
    combineReducers({ counter }),
    applyMiddleware(logger, thunk)
)

// 使用
// 状态映射                       需要加上key
const mapStateToProps = state => state.counter
```

### [浅析Redux 的 store enhancer](https://www.jianshu.com/p/04d3fefea8d7)
### [reduce与redux中compose函数](https://www.jianshu.com/p/c9dfe57c4a4e)

## react 路由
> 只需要安装 [react-router-dom](https://reacttraining.com/react-router) 就够了，无需安装 react-router

### react-router-dom
1. 特点
 - 路由也是组件（是视图的一部分）
 - 分布式配置
 - 包含是匹配（可能匹配多个路由）

2. 安装
`npm install --save react-router-dom`

3. 使用
```js
import React, { Component } from 'react'
import { BrowserRouter, Link, Route, Switch } from 'react-router-dom'

function Home() {
    return (
        <div>home</div>
    )
}
function About() {
    return (
        <div>About</div>
    )
}
function User() {
    return (
        <div>User</div>
    )
}

export default class RouterSample extends Component {
    render() {
        return (
            <BrowserRouter>
                <ul>
                    <li>
                        <Link to="/">home</Link>
                    </li>
                    <li>
                        <Link to="/about">about</Link>
                    </li>
                    <li>
                        <Link to="/user">user</Link>
                    </li>
                </ul>

                {/* 路由配置 switch: 当前路由会匹配第一个匹配到的route，然后结束匹配 */}
                <Switch>
                    <Route path="/about" component={About} />
                    <Route path="/user" component={User} />
                    <Route path="/" component={Home} />
                </Switch>
            </BrowserRouter>
        )
    }
}
```
如果加上了`<Swith />` ，那么当前路由就会在其中的路由中只匹配一个（第一个匹配到的）。
注意：如果 `<Route />` 都有`path`属性，那么应该把 `path="/"` 放到最后一个，才不会阻断其他路由的匹配。

```js
<Route path="/" component={Home} />
```

#### 路由传参

**在path中使用占位符传参 `path="/detail/:course"`**
```js
<ul>
    <li><Link to="/detail/web">web</Link></li>
    <li><Link to="/detail/python">python</Link></li>
    <li><Link to="/detail/java">java</Link></li>
</ul>


<Switch>
    <Route path="/detail/:course" component={Detail}></Route>
</Switch>

// Detail 组件获取参数
// props 解构: {match, history, location}
function Detail({match, history, location}) {
    return (
        <div>
            {match.params.course}
            <button onClick={history.goBack}>返回</button>
            <button onClick={() => history.push('/')}>回首页</button>
        </div>
    )
}
```

**使用 `history.push()` 传参**
```js
function Detail({match, history, location}) {
    return (
        <div>
            {match.params.course}
            <button onClick={() => history.push({
                pathname: '/',
                state: {foo: 'bar'},
                name: 'tom'
            })}>回首页, 带参数</button>
        </div>
    )
}

// Home 组件获取参数
function Home({match, history, location}) {
    console.log(location);// => {pathname: "/", state: {foo:"bar"}, name: "tom", search: "", hash: "", key: "yggyvn"}
    return (
        <div>...</div>
    )
}
```

#### 404 页面

只要 `<Route />` 去掉 `path` 就可以匹配到这个路由
```js
{/* 404页面  但是必须放在 <Switch /> 里的最后一个 */}
<Route component={NotMatch} />
```

#### 路由嵌套

假设我们有一个user链接，user组件下有个人信息和我的订单
```js
<Link to="/user">user</Link>
```

user 组件
```js
function User() {
    return (
        <div>
            <h2>用户中心</h2>
            
            {/* 组件里嵌套 Link 路由 */}
            <Link to="/user/me">个人信息</Link>
            <Link to="/user/order">我的订单</Link>

            {/* 路由配置 */}
            <Switch>
                <Route path="/user/me" component={()=>(<div>个人信息</div>)}/>
                <Route path="/user/order" component={()=>(<div>订单信息</div>)}/>

                {/* 重定向 */}
                <Redirect to="/user/me" />
            </Switch>
        </div>
    )
}
```

#### 路由守卫

如果用户登录了，就跳转到对应组件，如果没有登录，则跳转到登录页面

1. 定义可以验证的高阶组件

```js
function PrivateRoute({ component: Component, ...rest }) {
    return (
        // 返回的是 Route
        <Route {...rest} render={
            (props) => (
                auth.isLogin ?
                    <Component {...props} /> : // 登录了就直接去对应的组件
                    <Redirect to={{ // 否则就重定向去登录页面
                        pathname: '/login',
                        state: { from: props.location.pathname }
                    }} />
            )
        } />
    )
}
```
render和component选项二选一，render 可以根据条件来渲染组件的函数。

2. 使用
```js
<Route path="/login" component={Login} />

<PrivateRoute path="/user" component={User} />
```

定义Login组件
```js
class Login extends Component {
    constructor(props) {
        super(props);
        this.state = { isLogin: false };
    }

    login = () => {
        auth.login(() => {
            this.setState({isLogin: true});
        })
    }

    render() {
        console.log('render');
        // 回跳地址
        const from = this.props.location.state.from || '/';
        // 如果登录了就直接到 回跳地址
        if (this.state.isLogin) return <Redirect to={from} />

        return (
            <div>
                <h2>登录</h2>
                <input type="button" value="登录" onClick={this.login} />
            </div>
        )
    }
}

const auth = {
    isLogin: false,
    login(cb) {
        let t = setTimeout(() => {
            this.isLogin = true;
            cb && cb();
            clearTimeout(t);
        }, 2000);
    }
}
```

### 路由守卫 + redux状态管理

#### 定义 userReducer

```js
const initState = {
    isLogin: false,
    userInfo: {}
}

export default (state=initState, { type, payload }) => {
    switch(type) {
        case 'login':
            return {
                ...state,
                isLogin: true
            }
            break;
        default:
            return state;
    }
}

// 异步登录
export function asyncLogin(payload) {
    // 异步操作要返回一个函数
    return (dispatch, getState) => {
        let t = setTimeout(() => {
            dispatch({ type: 'login', payload})
            clearTimeout(t)
        }, 2000);
    }
}
```

`mapDispatchToProps`：如果是异步操作需要返回一个函数；如果是同步操作，直接返回动作指令

```js
// 同步
function add() {
    // 返回一个动作指令
    return { type: 'add' }
}
// 异步
export function asyncLogin(payload) {
    // 异步操作要返回一个函数
    return (dispatch, getState) => {
        // todo
        dispatch({ type: 'login', payload})
    }
}
```

#### 使用store

挂载 store

```js
import ReactDOM from 'react-dom'
import { Provider } from 'react-redux'
import store from '../src/store'

ReactDOM.render(
    <Provider store={store}>
        <RouterSample></RouterSample>
    </Provider>,
    document.querySelector('#root')
)
```

connect 组件
```js
import { connect } from "react-redux";
import { asyncLogin } from '../store/modules/userReducer'

const mapStateToProps = state => state.user;
const mapDispatchToProps = { asyncLogin }

// 路由守卫：定义可以验证的高阶组件
@connect(mapStateToProps)
class PrivateRoute extends Component {
    render() {
        const { component: Component, isLogin, ...rest } = this.props;
        console.log(this.props);
        return (
            // 返回的是 Route  传入 rest 目的是为了去掉 component 选项，否则 render() 会被忽略
            <Route {...rest}
                render={props =>
                    isLogin ?
                        <Component {...props} /> :
                        <Redirect to={{
                            pathname: '/login',
                            state: { from: props.location.pathname }
                        }} />

                }
            />
        )
    }
}

// 登录组件
@connect(mapStateToProps, mapDispatchToProps)
class Login extends Component {
    render() {
        // 回跳地址
        const from = this.props.location.state.from || '/';
        if (this.props.isLogin) return <Redirect to={from} />

        return (
            <div>
                <h2>登录</h2>
                <input type="button" value="登录" onClick={() => this.props.asyncLogin()} />
            </div>
        )
    }
}
```

`<PrivateRoute />` 组件中返回的 `<Route component />`与`<Route render />`不能同时使用，`<Route render />`会被忽略掉。所以 `<Route />` 传参数的时候，应该将`this.props.component`去掉，否则后面定义的 `render()` 会被忽略

```js
const { component: Component, isLogin, ...rest } = this.props;

// ...
    <Route {...rest} />
// ...
```

当 store 中 `state.isLogin` 发生变化的时候，被`@connect(mapStateToProps)`
包裹的`PrivateRoute`组件就会重新渲染。从而根据条件渲染组件。


## 使用 redux-saga 替代 redux-thunk

> [redux-saga 中文](https://redux-saga-in-chinese.js.org/)

`redux-saga` 是一个用于管理应用程序的库，它的目标是让副作用（例如**异步获取数据**，访问浏览器缓存等）管理更容易，执行更高效，测试更简单，在处理故障时更容易。

+ 安装 `npm install redux-saga -S`
+ 使用：用户登录`saga`实现

1. 创建 `store/sagas.js`
```js
import { call, put, takeEvery } from 'redux-saga/effects';

// 模拟登录接口
const userService = {
    login: function({ uname, pwd }) {
        return new Promise((resolve, reject) => {
            setTimeout(_ => {
                if (uname == 'tom' && pwd == '123') {
                    resolve({ id: 1, name: 'tom' });
                } else {
                    reject('用户名或密码错误')
                }
            }, 1000)
        })
    }
}

// work saga
function* fetchUser(action) {
    try {
        const result = yield call(userService.login, { uname: action.uname, pwd: action.pwd });
        yield put({ 'loginSuccess', result });
    } catch (err) {
        yield put({ type: 'loginFailure', message: err })
    }
}

// mySaga
function* mySaga() {
    yield takeEvery('login_request', fetchUser)
}
export default mySaga;
```

- call: 通过 call 去调用异步函数

`call(userService.login, {uname: 'tom', pwd: '123' })`

第一个参数是 异步函数，第二个参数是传递给异步函数的参数

- put：通过 put 派发一个 reducer 的 action , 此处的 type 就是reducer中的 action.type

*实际上就是触发了 reducer 的 action.type, 然后更新状态*

登录成功：
`put({ type: 'loginSuccess', result })`

登录失败：
`put({ type: 'loginFialure', message })`

- takeEvery：事件监听，监听一个action, 当action被触发时，就会调用相应的 work saga

`takeEvery('login_request', fetchUser)`

2. 修改 userReducer.js
```js
const initialState = {
    loading: false,
    isLogin: false,
    error: '',
    userInfo: {}
}
export default (state=initialState, action) => {
    switch(action.type) {
        case 'requestLogin':
            return { loading: true, isLogin: false, error: '' };
        case 'loginSuccess':
            return { loading: false, isLogin: true, error: '' };
        case 'loginFailure':
            return { loading: false,  isLogin: false, error: action.message }
        default:
            return state
    }
}
export function login (payload) {
    // 返回的 action.type 是 mySaga 中`takeEvery()`监听的那个 type, 而不是reducer中的 action.type
    return { type: 'login_request', payload }
}
```

直接返回一个 dispatch 即可（类似 redux 同步dispatch）


3. 注册saga `store/index.js`

```js
// 其他import
// ...

// 引入 saga 中间件
import createSagaMiddleware from 'redux-saga';
// 引入 mySaga
import mySaga from './sagas'

// 1. 创建 saga 中间件,,执行一下createSagaMiddleware方法
const sagaMiddleware = createSagaMiddleware();

// 2. 使用 saga 中间件
const store = createStore(
    combineReducer({ user }),
    applyMiddleware(logger, sagaMiddleware), // 因为 thunk 与saga的作用是一样的，所以此处去除了 thunk.
)

// 3. 运行 saga 的事件监听
sagaMiddleware.run(mySaga);

export default store;
```

在使用上: saga 比 thunk 稍微复杂一点

4. 使用状态 RouteSapmle.js

```js
import { login } from '../store'
const mapStateToProps = state => state.user
const mapDispatchToProps = {
    login
}

class Login extends Component {
    render() {
        const uname = 'tom'
        const pwd = '123';
        return (
            <div>
                <button onClick={()=>this.props.login({ uname, pwd })}>登录</button>
            </div>
        )
    }
}
```

## redux-saga 与 redux-thunk 的区别
1. 一致性

thunk 可以接收 function 的 action ; saga 是纯对象的解决方案。在thunk中，如果是异步行为，需要返回一个函数，而不是对象；saga就不管同步异步都返回对象

2. 功能性

saga 使用 generator 解决异步问题，可以非常容易的使用同步的方式编写异步代码，避免回调地狱的问题，逻辑控制也变得非常清楚；而且 saga 提供了很多有用的帮助方法(api)来帮助我们解决开发中遇到的一些问题，比如节流等等。而 thunk 不具备这些

### thunk 与 saga 的选型

如果项目比较小，复杂性比较低，使用 thunk，反之复杂的大项目使用 saga
