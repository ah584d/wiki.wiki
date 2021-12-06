### Always use hooks first

https://dmitripavlutin.com/react-hooks-mistakes-to-avoid/#1-do-not-change-hooks-invocation-order

"_hooks are always invoked in the same order._
 _Here's a good practice that helps to avoid conditional rendering of hooks_"


### Avoid Stale state
https://dmitripavlutin.com/react-hooks-mistakes-to-avoid/#2-do-not-use-stale-state
"_If you use current state to calculate the next state, always use a functional way to update the state: setValue(prevValue => prevValue + someResult)._"