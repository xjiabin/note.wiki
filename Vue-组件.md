
# Vue 组件

[toc]

> `var regToString = /\/\*([\s\S]+?)\*\//;`

## 1. 基于 `mint-ui` `infinite-scroll` 的无限滚动组件
```js
/**
 * 无限滚动: 默认为全屏滚动，若不需要全屏，可自定义计算 wrapperHeight 的值
 * loading: false, // 是否能触发无限滚动: 若为真，则无限滚动不会被触发
 * allLoaded: false, // 是否加载所有数据
 * className: 'main-wrapper', // 自定义的类名，用于编写页面样式
 */
Vue.component('infinite-scroll', {
    props: ['loading', 'allLoaded', 'className'],
    data: function() {
        return {
            wrapperHeight: 0,
        }
    },
    mounted: function() {
        this.wrapperHeight = document.documentElement.clientHeight;
    },
    methods: {
        loadMore: function() {
            this.$emit('load');
        }
    },
    template: function() {
        /*
        <div class="scroll-wrapper" ref="wrapper" :style="{ height: wrapperHeight + 'px' }">
            <div :class="className" v-infinite-scroll="loadMore" infinite-scroll-disabled="loading" infinite-scroll-distance="50">
                <!-- 内容 -->
                <slot name="content"></slot>

                <p v-show="allLoaded" class="all-loaded">
                    <slot name="notdata">没有更多记录了...</slot>
                </p>
            </div>
            <p v-show="loading && !allLoaded" class="page-infinite-loading">
                <mt-spinner type="fading-circle"></mt-spinner>
                加载中...
            </p>
        </div>
         */
    }.toString().match(regToString)[1]
});

```

```scss
.page-infinite-loading {
    height: to750(100);
    line-height: to750(100);
    text-align: center;
    color: #393939;
    font-size: to750(26);
    div {
        display: inline-block;
        vertical-align: middle;
        margin-right: 5px;
    }
}
.all-loaded {
    margin-top: to750(100);
    margin-bottom: to750(60);
    text-align: center;
    font-size: to750(26);
    color: #666;
}
```

**使用方式**
```html
<infinite-scroll @load="loadMore" :loading="loading" :all-loaded="allLoaded" :class-name="className">
    <template slot="content">
    </template>
    <template slot="notdata">
    </template>
</infinite-scroll>

<script>
    // ...
    new Vue({
        // ...
        data: function() {
            return {
                loading: false, // 是否能触发无限滚动: 若为真，则无限滚动不会被触发
                allLoaded: false, // 是否加载所有数据
                className: 'record-wrapper', // 自定义的类名，用于编写页面样式
            }
        }
    });
</script>
```


## 2. 基于 `mint-ui` `mt-swipe` 的轮播图组件

```js
/**
 * 轮播播放视频
 * swipers: [], 为你的轮播图数据
 */
Vue.component('z-vswiper', {
    props: ['swipers'],
    methods: {
        swiperBtnClick: function (url, n) {
            console.log('hehe');
            return;
        },
    },
    template: function () {
        /*
        <mt-swipe :auto="4000" :showIndicators="swipers&&swipers.length>1">
            <template v-for="(item,n) in swipers">
                <mt-swipe-item>
                    <a class="home-swiper-a" href="javascript:void(0);" @click="swiperBtnClick(item.href,n)">
                        <img  :src="item.pic">
                    </a>
                </mt-swipe-item>
            </template>
        </mt-swipe>
        */
    }.toString().match(regToString)[1]
});

```

```scss
.banner {
    height: to750(361);
}
```

**使用方式**

```html
<z-vswiper :swipers="swipers"></z-vswiper>
```

## 3. 获取验证码组件
```js
Vue.component('v-code', {
    props: ["value", 'tel'],
    data: function () {
        return {
            defaultText: '获取验证码',
            text: '',
            isLock: false,
            defautSeconds: 60,
            curSeconds: 0,
            countDownClass: '',
            interValF: '',
        }
    },
    mounted: function () {
        this.text = this.defaultText;
    },
    methods: {
        getVCode: function () {
            var self = this;
            if (self.isLock) return;
            if (!tool.isPhone(self.tel)) {
                self.$toast('手机号码不正确');
                return;
            }
            self.isLock = true;
            POST('/Home/Index/sUsms', {
                utel: self.tel
            }, function (data) {
                if (data.scode) {
                    self.curSeconds = self.defautSeconds;
                    self.text = '重新获取' + self.curSeconds + 's';
                    self.interValF = setInterval(function () {
                        self.curSeconds--;
                        if (self.curSeconds < 0) {
                            clearInterval(self.interValF);
                            self.text = self.defaultText;
                            self.isLock = false;
                        } else {
                            self.text = '重新获取' + self.curSeconds + 's';
                        }
                    }, 1000);
                } else {
                    self.isLock = false;
                }
                self.$toast(data.smsg);


            }, function () {
                self.isLock = false;
            });
        }
    },
    template: function () {
        /*
            <div class="vcode-btn" :class="isLock?'grey-vcode':''" @click="getVCode">{{ text }}</div>
         */
    }.toString().match(regToString)[1]
});

```

```css
.vcode-btn {
    width: 2.1rem;
    height: 0.8rem;
    text-align: center;
    font-size: 0.28rem;
    color: #fff;
    line-height: 0.8rem;
    border-radius: 0.03rem;
    opacity: 0.9;
    background: linear-gradient(0deg, #FF636B 0%, #FA2457 100%);
    background: -webkit-linear-gradient(0deg, #FF636B 0%, #FA2457 100%);
}
.vcode-btn.grey-vcode {
   background: #bbbbbb;
}
```

**使用方式**
```html
<v-code :tel="tel"></v-code>
```

## 4. 底部导航组件
```js
/**
 * 底部导航组件
 * props: ['showFooter'], 当前导航所在的下标 1，2，3，4
 */
Vue.component('w-footer', {
    props: ['showFooter'],
    data: function () {
        var domainUrl = 'Public/weChatStore/img/';  // 导航图标的基本路径
        var normalFoot = 'nol.png'; // 未选中的图标
        var selFoot = 'sel.png';    // 选中的图标
        var ftDatas = [{
                url: 'index.html',
                baseImgUrl: 'icon_tabbar_home_',
                text: '首页',
                isActive: false,
            },
            {
                url: 'classify.html',
                baseImgUrl: 'icon_tabbar_classify_',
                text: '分类',
                isActive: false,
            },
            {
                url: 'shoppingCard.html',
                baseImgUrl: 'icon_tabbar_cart_',
                text: '购物车',
                isActive: false,
            },
            {
                url: 'mycenter.html',
                baseImgUrl: 'icon_tabbar_profiles_',
                text: '我的',
                isActive: false,
            },
        ];
        for (var i = 0; i < ftDatas.length; i++) {
            var footNode = ftDatas[i];
            if (this.showFooter && (this.showFooter - 1) == i) {
                footNode.isActive = true;
                footNode.baseImgUrl = domainUrl + footNode.baseImgUrl + selFoot;
            } else {
                footNode.baseImgUrl = domainUrl + footNode.baseImgUrl + normalFoot;
            }

        }
        return {
            ftDatas: ftDatas
        }
    },
    mounted: function () {},
    methods: {},
    template: function () {
        /*
          <div class="nav-box">
            <a class="nav-item" v-for="(item,index) in ftDatas" :class="item.isActive?'active':''" :href="item.url&&!item.isActive?item.url:'javascript:void(0);'">
                <div class="icon-box small-icon-box">
                  <img :src="item.baseImgUrl">
                </div>
                {{item.text}}
            </a>
          </div>  
         */
    }.toString().match(regToString)[1]
});
```

```css
.nav-box {
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;
    height: 0.98rem;
    background-color: #fff;
    box-shadow: 0.01rem 0px 0.05rem rgba(47, 47, 47, 0.1);
    text-align: center;
}
.nav-box .nav-item {
   width: 1.8rem;
   height: 0.98rem;
   display: inline-block;
   font-size: 0.22rem;
   color: #BBBBBB;
   vertical-align: top;
}
.nav-box .icon-box {
    width: 0.5rem;
    height: 0.5rem;
    margin:0 auto;
    text-align: center;
    margin-top: 0.08rem;
}
.nav-box .icon-box.small-icon-box > img {
    height: 0.38rem;
    margin-top:0.06rem;
}
.nav-box .icon-box > img {
    height: 0.4rem;
    margin-top:0.05rem;
}
```

**使用方式**
```html
<!-- 首页 -->
<w-footer :show-footer='1'></w-footer>
```

## 5. 基于 mint-ui 的弹框(picker)省市区三级联动地址选择器

```js
var myaddress = {}; // 省市区的数据

/**
 * 基于mint-ui的弹框picker省市区三级联动地址选择器
 * 
 * 作者：xilong
 * 链接：https://www.jianshu.com/p/cdd3b4c1e6b5
 * 來源：简书
 * 
 * 首先需要去下载一个包含中国省份，城市，区县的数据。如下：
 * https://github.com/artiely/Administrative-divisions-of-China（里面包含二级联动数据，三级联动数据，四级联动数据等，找到自己需要的）
 * https://github.com/modood/Administrative-divisions-of-China（一个更好的中国地区数据，推荐用这个）
 */
Vue.component('w-address', {
    data: function () {
        return {
            popupVisible: false,
            myAddressSlots: [{
                    flex: 1,
                    defaultIndex: 1,
                    values: Object.keys(myaddress), //省份数组
                    className: 'slot1',
                    textAlign: 'center'
                }, {
                    flex: 1,
                    values: [],
                    className: 'slot2',
                    textAlign: 'center'
                }, {
                    flex: 1,
                    values: [],
                    className: 'slot3',
                    textAlign: 'center'
                }
            ],
            myAddressProvince: '省',
            myAddressCity: '市',
            myAddresscounty: '区/县',
        }
    },
    computed: {},
    watch: {},
    created: function () {},
    mounted: function () {
        this.$nextTick(() => { //vue里面全部加载好了再执行的函数   （类似于setTimeout）
            this.myAddressSlots[0].defaultIndex = 0
            // 这里的值需要和 data 里面 defaultIndex 的值不一样才能够初始化
            // 因为我没有看过源码（我猜测是因为数据没有改变，不会触发更新）
        });
    },
    methods: {
        openPick: function () {
            this.popupVisible = true;
        },
        closePick: function () {
            this.popupVisible = false;
        },
        onAddressChange(picker, values) {
            if (myaddress[values[0]]) { // 这个判断类似于v-if的效果（可以不加，但是vue会报错，很不爽）
                picker.setSlotValues(1, Object.keys(myaddress[values[0]])); //  Object.keys()会返回一个数组，当前省的数组
                picker.setSlotValues(2, myaddress[values[0]][values[1]]); //  区/县数据就是一个数组
                this.myAddressProvince = values[0];
                this.myAddressCity = values[1];
                this.myAddresscounty = values[2];
                var _opt = {
                    province: this.myAddressProvince,
                    city: this.myAddressCity,
                    county: this.myAddresscounty
                }
                this.$emit("vchange", _opt);
            }
        },
    },
    template: function () {
        /*
            <mt-popup v-model="popupVisible" position="bottom" class="addree-sel-box">
                <div class="close-btn" @click="closePick"></div>
                <div class="top-box">
                    <div class="title-box">
                        请选择所在地区
                    </div>
                </div>
                <mt-picker :slots="myAddressSlots" @change="onAddressChange"></mt-picker>
            </mt-popup>
         */
    }.toString().match(regToString)[1]
});
```