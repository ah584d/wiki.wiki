### Interviews questions

* https://github.com/lydiahallie/javascript-questions
* https://github.com/h5bp/Front-end-Developer-Interview-Questions
* https://angularjobs.com/learn/angular-interview-questions/
* https://quiz.typeofnan.dev/
* https://jakearchibald.com/2021/export-default-thing-vs-thing-as-default/
* https://jsisweird.com/

### https://jskatas.org/#bundle-es1-learn-by-rewriting
```
function indexOf(arrayToScan, searchElem, indexFrom) {
  if(typeof arrayToScan === 'number') throw new TypeError();
  
  if(!arrayToScan || arrayToScan.length ===0 ) return -1;
  
  let index = indexFrom && indexFrom >= 0 ? indexFrom : 0;
  for(index; index< arrayToScan.length; index++){
    if(arrayToScan[index] === searchElem) {
      return index;
    }
  }
  return -1;
}
```