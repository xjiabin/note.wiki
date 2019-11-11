## react组件通常是通过`class`实现的，而如果该组件不涉及任何逻辑，只是纯粹的页面展示工作时，可使用普通函数的方式实现
```jsx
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
```jsx

// 数据绑定
export default C1 class extends Component {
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

// 事件处理
export default class C2 extends Component {
    constructor(props) {
        super(props)
        this.state = {
            input: ''
        }
    }

    

    render() {
        return (
            <div>
                <p>react中没有双向数据绑定，只能通过onChange来改变属性：
                    <input type="text" onChange={this.inputChange} />
                </p>
            </div>
        )
    }
}
```

## react 组件之间的传值：`props`
1. 父组件传值给子组件：
```js
// 父组件
<Cart data={this.state.cart} />

// 子组件接收
function() {
}
```

2. 