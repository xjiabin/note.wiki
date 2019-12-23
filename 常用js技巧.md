
## js 操作dom节点样式时，为兼容浏览器而添加css前缀
```js
let elementStyle = document.createElement('div').style
let vendor = (() => {
  let transformNames = {
    webkit: 'webkitTransform',
    Moz: 'MozTransform',
    O: 'OTransform',
    ms: 'msTransform',
    standard: 'transform'
  }

  // 遍历当前浏览器适用的key
  for (let key in transformNames) {
    if (elementStyle[transformNames[key]] !== undefined) {
      return key
    }
  }

  // 所有都不支持，（这个浏览器肯定是有毛病的）
  return false
})()

export function prefixStyle(style) {
  if (vendor === false) return false

  if (vendor === 'standard') return style

  return vendor + style.charAt(0).toUpperCase() + style.substr(1)
}
```

## 根据模板格式化日期格式
```js
/**
 * 根据模板格式化日期格式
 * @param {*} date 格式化的时间
 * @param {*} fmt 格式化的模板 YYYY-MM-DD hh:mm:ss
 */
export function formatDate(date, fmt) {
    // 因为年份是4位数, 所以先匹配替换模板中的年份格式
    if (/(Y+)/.test(fmt)) {
        fmt = fmt.replace(RegExp.$1, date.getFullYear());
    }

    // 模板正则对象
    let o = {
        'M+': date.getMonth() + 1,
        'D+': date.getDay(),
        'h+': date.getHours(),
        'm+': date.getMinutes(),
        's+': date.getSeconds()
    }

    for (let k in o) {
        // 先转换为字符串
        let str = o[k] + '';

        // 动态生成模板正则, 匹配模板格式; 如果模板的月日是一位数 不需要补0
        if (new RegExp(`(${k})`).test(fmt)) {
            fmt = fmt.replace(RegExp.$1, (RegExp.length === 1) ? str : /* 补零 */ padLeftZero(str))
        }
    }

    // 返回替换之后的模板
    return fmt;
}
```

## 在字符串左侧添加0
```js
/**
 * 在字符串左侧添加0
 * @param {*} str 需要填充的字符串
 */
function padLeftZero(str) {
    // 截取字符串的长度位数之后的字符串
    // 如果传入的是 1 => 001 => 01
    // 如果传入的是 11 => 0011 => 11
    return ('00' + str).substr(str.length)
}
```

## 补足字符串长度
```js
/**
 * 使用占位符补足字符串长度(此处默认用 0补)
 * @param {*} num 需要填充的字符串
 * @param {*} n 需要填充的字符串长度(默认2 => 01)
 */
function _pad(num, n = 2) {
  let len = num.toString().length
  while(len < n) {
    num = '0' + num
    len++
  }
  return num
},
```

## 洗牌函数
```js
/**
 * 从min到max之间随机取一个整数（包括max）
 * @param {*} min 最小值
 * @param {*} max 最大值
 */
function getRandomInt(min, max) {
  return Math.floor(Math.random() * (max - min + 1) + min)
}
/**
 * 洗牌函数
 * @param {*} arr 需要洗牌的数组
 */
export function shuffle(arr) {
  let _arr = arr.slice(0)
  for (let i = 0; i < _arr.length; i++) {
    let j = getRandomInt(0, i)
    let t = _arr[i]
    _arr[i] = _arr[j]
    _arr[j] = t
  }

  return _arr
}
```

## jsonp的封装

```js
import originJsonp from 'jsonp'

export default function jsonp(url, data, option) {
  url += (url.indexOf('?') < 0 ? '?' : '&') + param(data)

  return new Promise((resolve, reject) => {
    originJsonp(url, option, (err, data) => {
      if (!err) {
        resolve(data)
      } else {
        reject(err)
      }
    })
  })
}

export function param(data) {
  let url = ''
  for (var k in data) {
    let value = data[k] !== undefined ? data[k] : ''
    url += '&' + k + '=' + encodeURIComponent(value)
  }
  return url ? url.substring(1) : ''
}

```

## 节流函数
```js

function debounce(func, wait, immediate) {
  let timeout, args, context, timestamp, result;
  const later = function() {
    // 据上一次触发时间间隔
    const last = +new Date() - timestamp;
    // 上次被包装函数被调用时间间隔last小于设定时间间隔wait
    if (last < wait && last > 0) {
      timeout = setTimeout(later, wait - last);
    } else {
      timeout = null;
      // 如果设定为immediate===true，因为开始边界已经调用过了此处无需调用
      if (!immediate) {
        result = func.apply(context, args);
        if (!timeout) context = args = null;
      }
    }
  }
  return function(...args) {
    context = this;
    timestamp = +new Date();
    const callNow = immediate && !timeout;
    // 如果延时不存在，重新设定延时
    if (!timeout) timeout = setTimeout(later, wait);
    if (callNow) {
      result = func.apply(context, args);
      context = args = null;
    }
    return result;
  }
}
```


