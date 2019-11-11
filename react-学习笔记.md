## react组件通常是通过`class`实现的，而如果该组件不涉及任何逻辑，只是纯粹的页面展示工作时，可使用普通函数的方式实现
```jsx
// 1. class 方式
import React, { Component } from 'react'
class App extents Component {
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