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
     function promiseOne(fn) {
      var callbacks = [];  //callbacks为数组，因为可能同时有很多个回调
      this.then = function (onFulfilled) {
        callbacks.push(onFulfilled);
        return this;
      };
      function resolve(value) {
        callbacks.forEach(function (callback) {
            callback(value);
        });
      }
      fn(resolve);
    }
    
    
 




