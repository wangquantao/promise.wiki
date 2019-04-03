# promise 源码解析
## 一、简介
   Promise 是异步编程的一种解决方案，比传统的解决方案——回调函数和事件——更合理和更强大。它由社区最早提出和实现，ES6 将其写进了语言标准，统一了用法，原生提供了Promise对象。一些简单介绍和详细用法请移步 http://es6.ruanyifeng.com/#docs/promise
## 二、手撕源码
 在我们分析源码之前模拟一种场景，假如es6没有promise对象，我们自己实现一种异步操作该如何实现。  
 现有如下需求，用户需要异步获取用户的Id信息
    
   ###  1、定义使用promise的方法
    function getUserId() {
      return new promise(function (resolve) {
          //这里模拟后台返回的Id 信息为123
          let id = 123;
          resolve(id);
      });
    }
    
   ###  2、处理获取到的Id信息，这里只是简单的打印
     new getUserId()
         .then(function (id) {
           console.info(id);
         });
   ###   3、定义我们自己的promise方法
     function promise(fn) {
      var callbacks = [];  //callbacks为数组，因为可能同时有很多个回调
      this.then = function (onFulfilled) {
        callbacks.push(onFulfilled);
        return this;//可以让then方法链式调用
      };
      function resolve(value) {
        callbacks.forEach(function (callback) {
            callback(value);
        });
      }
      fn(resolve);
    }
   
  **  注意：上面的方法大致原理为，用户调用getUserId返回的promise方法中的then方法，此方法的目的只为了将异步回调函数放入一个回调数组中

供resolve方法消费，但是这里会有一个问题，用户在callbacks数组塞值之前有可能resolve方法就已经执行完了，所以就需要一种解决方案让

resolve在所有的then方法执行完成之后执行，这里用到了setTimeout(fn,0)方法，可以将resolve方法放到执行队列的最后，不懂的可以自行度娘。

### 改造后的方法如下：
     function promiseTwo(fn) {
      var callbacks = [];
      this.then = function (onFulfilled) {
        callbacks.push(onFulfilled);
        return this;//可以让then方法链式调用
      };
      function resolve(value) {
        setTimeout(function () {
            callbacks.forEach(function (callback) {
                callback(value);
            });
        }, 0)
      }
      fn(resolve);
     }
    
     

   注意：上面的方法依然存在问题：如果Promise异步操作已经成功，这时，在异步操作成功之前注册的回调都会执行，但是在Promise异步操作成功这之后调用的then注册的回调就再也不会执行了；解决方案：加入状态，es6中有三种状态pending，fulfilled，rejected
 
   ### 改造后的方法如下：
     function promise(fn) {
       var state = 'pending',
       value = null,
       callbacks = [];

       this.then = function (onFulfilled) {
         if (state === 'pending') {
            callbacks.push(onFulfilled);
            return this;
         }
         onFulfilled(value);
         return this;
      };

      function resolve(newValue) {
        value = newValue;
        state = 'fulfilled';
        setTimeout(function () {
            callbacks.forEach(function (callback) {
                callback(value);
            });
        }, 0);
      }
       fn(resolve);
      }
    
 




