## Redux总体概述
    ##  在 Redux 中，State 只能通过 action 来变更。Reducer 就是根据 action 的语义来完成 State 变更的函数。Reducer 的执行是同步的。在给定 initState 以及一系列的 actions，无论在什么时间，重复执行多少次 Reducer，都应该得到相同的 newState。这使得你的应用程序的状态是可以被 Log 以及 Replay 的。这种确定性，降低了前端开发所面临的复杂状态的乱入问题。确定的状态、再加上 Hot-Reloaidng 和相应的 Dev-Tool，使得前端应用的可控性大大增强了。
   ## 主要有三部分组成：Reducer  Store  Action.type
## Reducer 
   ## 一个 Reducer 可以处理多种 action.type，而 一种 action.type 也可能被多个 Reducers 处理，这是多对多的关系
## Store 
   ## 在 Redux 中，Store 对象就是用来维护应用程序状态的对象。构造 Store 对象，仅需要提供一个 Reducer 函数即可。如前所述，这个 Reducer 函数是负责解释 Action 对象的语义，从而改变其内部状态（也就是应用程序的状态）。
   ## Store 对象有两个主要方法，一个次要方法：
      1. store.getState(): 获取最近的内部状态对象。
      2. store.dispatch(action): 将一个 action 对象发送给 reducer。
      次要方法为：const unsure = store.subscribe(listener)，在React+ Redux中不建议使用。
