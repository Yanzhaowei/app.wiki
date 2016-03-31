## Redux总体概述
   ## Redux是目标应用状态的管理，和React没有直接关系。React-Redux 是Redux针对React/React Native 状态的binding.在Redux 中，State 只能通过 action 来变更。Reducer 就是根据 action 的语义来完成 State 变更的函数。Reducer 的执行是同步的。在给定initState 以及一系列的 actions，无论在什么时间，重复执行多少次 Reducer，都应该得到相同的 newState。这使得你的应用程序的状态是可以被Log 以及 Replay 的。这种确定性，降低了前端开发所面临的复杂状态的乱入问题。确定的状态、再加上 Hot-Reloaidng 和相应的 Dev-Tool，使得前端应用的可控性大大增强了。
   ## 主要有三部分组成：Reducer  Store  Action.type

## Reducer 
   ## 一个 Reducer 可以处理多种 action.type，而 一种 action.type 也可能被多个 Reducers 处理，这是多对多的关系

## Store 
   ## 在Redux 中，Store 对象就是用来维护应用程序状态的对象。构造 Store 对象，仅需要提供一个 Reducer 函数即可。如前所述，Reducer 函数是负责解释Action 对象的语义，从而改变其内部状态（也就是应用程序的状态）。

   ## Store 对象有两个主要方法，一个次要方法：
      1. store.getState(): 获取最近的内部状态对象。
      2. store.dispatch(action): 将一个 action 对象发送给 reducer。
      次要方法为：const unsure = store.subscribe(listener)，在React+ Redux中不建议使用。
## Action 
   ## Redux 要求action是可以被序列化的，这使得应用程序的状态保存   回放  Undo之类的功能可以被实现。actions中不能包含不可以被序列化的字段。action 必须有type的属性，其他可选。

## 总结
   1. 核心概念是 Map/Reduce 中的 Reduce。且 Reducer 的执行是同步，产生的 State 是 Immutable 的。
   2. 改变 State 只能通过向 Reducer dispatch actions 来完成。
   3. State的不同字段，可以通过不同的Reducers来分别维护.combineReducers负责组合这些Reducers，前提是每个Reducer只能维护自己关心的字段。
   4. Redux仅仅专注于应用状态的维护，reducer、dispatch/middleware 是两个常用扩展点、Higher-order Store 则仅针对需要扩展全部 Store 功能时使用。

####详细参考文档：
   1. http://www.jianshu.com/p/3334467e4b32
   2. http://camsong.github.io/redux-in-chinese/