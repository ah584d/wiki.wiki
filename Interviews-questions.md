### Write resume
* https://blog.bytebytego.com/p/the-top-3-resume-mistakes-costing?utm_source=profile&utm_medium=reader2

### Interviews questions

* https://github.com/lydiahallie/javascript-questions
* https://github.com/leonardomso/33-js-concepts
* https://github.com/h5bp/Front-end-Developer-Interview-Questions
* https://angularjobs.com/learn/angular-interview-questions/
* https://quiz.typeofnan.dev/
* https://jakearchibald.com/2021/export-default-thing-vs-thing-as-default/
* https://jsisweird.com/
* TS challenges:
  - https://blog.bitsrc.io/typescript-challenge-implement-the-built-in-omit-t-k-utility-type-5e953d5c94c
* excellent question: "'return await promise' vs 'return promise' in JavaScript" https://dmitripavlutin.com/return-await-promise-javascript/
* good js questions: https://medium.com/gitconnected/8-advanced-javascript-interview-questions-for-senior-roles-c59e1b0f83e1
* tricky js questions:https://javascript.plainenglish.io/interviewer-can-x-x-return-true-in-javascript-7e1d1fa7b5cd
* my google interview:https://javascript.plainenglish.io/interviewer-you-have-been-working-for-3-years-and-you-cant-answer-this-algorithm-question-5f79cba18e06
* React interview questions: https://dev.to/m_midas/44-react-frontend-interview-questions-2o63
* warming up algo question:https://javascript.plainenglish.io/interviewer-you-have-been-working-for-3-years-and-you-cant-answer-this-algorithm-question-5f79cba18e06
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

### Description


Responsibilities

    — Provide technical leadership to the development team in developing new features that drive mobile app engagement
    — Lead feature design and guide team members in best practice implementation
    — Participate in client and server-side development along with team members to support the goals of the mobile app
    — Ensure app provides superior user experience and performance
    — Manage ongoing maintenance to ensure smooth functionality
    — Participate in the planning process and provide estimations on the feasibility and complexity of new products/features
    — Collaborate with other engineering leaders to maintain alignment of design and architecture
    — Review code written by team members to ensure high-quality code


We expect

    — 8+ years of experience as a mobile app developer
    — BSc or higher in Computer Science or related
    — Deep hands-on experience in React Native development
    — Strong understanding of the mobile development life cycle, technologies, and architecture for both iOS and Android Platforms
    — Firm grasp of JavaScript
    — Web development using React and Node.js a plus
    — In-depth of understanding service layers in the backend to support rich front-end development using modern architecture paradigms
    — Familiarity with the Firebase platform
    — Experience working with local and remote team members a plus
    — Strong leadership and organizational skills
    — A team player with excellent interpersonal and communication skills
    — Fluent in written and spoken English
    — Get it done attitude

My Background

Hi I'm a software engineer with 20 years experience in multiple languages and platforms.
I have been working on mobile development for the last 3.5 years in React native.

I was part of a large project at XXXX, I developed B2C application many millions users a day.
The project was the end point customer application to manage billing , device upgrade, insurance , smart home management,
scam call filters....and so on.

I was a senior developer and was very involved in the large picture.
I lead many architecture deep changes, performance improvements, customer experience enhancements,
and in the day to day adding new features, by inspiring others developers.

I'm also BE programmer I developed many micro services managed by kubernetes, and was also internal lecturer of react native and node js.

I knew almost each line of code, I went through each pull request and I decide to leave after 7 years to meet new challenges.

I join recently a XXX start up, but this is not what I expected in term on domain expertise and business area.

In my personal life I'm married + 3 kids and my hobby is running marathon which describe the best my DNA, I never renounce to a fight to matter how much it is difficult

I' m searching technical challenge above all, interesting project.
my main quality are great organization and details attention


מחפש אתגר טכני לפני הכל
טכנולוגיות חדשות ותחום עיסוק חדש עבורי
צוות חזק
אווירה טובה
best practices
performance
התחלות חדשות של פרוייקטיים
different platform
web cloud FE/BE

שאלות לשאול:
- באיזה שעה אנשים מגיעים לעבודה?
- איך האווירה?
- איך מתקבלים העובדים החדשים? האם יש תוכנית קליטה מסודרת?
- האם יש עובדים עם ילדים ויודעים בכלל מה זה לגדל ילדים?
- האם כל קוד ריוויו הופך להיות סיפור של הפגנת אגו?
- באיזה שעה הדיילי?
- האם יש התחלות של פרוייקטים חדשים?
- האם יש עופק להתקדם?
- האם יש תקציב ללמידה?
- איך העבודה מול הצוותים האחרים?
- האם האנשים הוותיקים יותר מתנסים על החדשים
- מי ינהל אותי?
- האם יש דתיים בכלל או כולם יוצאים מאותו פס יצור - ת״א חילונים   

Open questions:
* knowledge sharing
* learning time
* electrical engineering
* code review
* code standard document
* mock server
* how many people per team
* which version of RN?
* UI/UX product R&D collaboration
* devops?
* open mind to introduce new technology
* design system
* app security / regulation ransomware , IOT 
* how many prog. per app? how many directory?
* UT? automation?
* thirds party security scanning?
* design review?
* offshore team?
* is there enough work for everyone
* silent strike
* career evolution
* hybrid work, how many days?
* corporate bureaucracy
* corona health policy 
*  1. what happened with previous person in post why did he left

### Definitions
* closure: A closure is a function that preserves the outer scope in its inner scope
### Roman to integer:
```
const dictionary = {
                     'I': 1,
                     'V': 5,
                     'X': 10,
                     'L': 50,
                     'C': 100,
                     'D': 500,
                     'M': 1000
                   };

var romanToInt = function(s) {
 const stringToArray = s.split('');
    let total=0;
    console.log('Array: ', stringToArray);
    let previous=-1;
    stringToArray.forEach((elem, index) => {
      console.log('elem:', dictionary[elem])
      if(dictionary[previous] < dictionary[elem]) {
        console.log('previous:', dictionary[previous], 'elem :', dictionary[elem]);
        total = total - dictionary[previous];
        total = total + (dictionary[elem]- dictionary[previous]);
      } else {
        total = total + dictionary[elem];
      }
      previous = elem;
      console.log('total:\n\n', total);
    });
    
    return total;
};


45, 15, 79, 90, 10, 55, 12, 20, 50
```
### Binary search
```
const inputArr = [5,6,7,8,9,23,25,45,56];
const divideAndConquere = (searchingTarget, searchingArrayTarget, startIndex, endIndex) => {

  startIndex= startIndex ?? 0;
  endIndex = endIndex ?? searchingArrayTarget?.length -1;

  console.log('startIndex, endIndex: ', startIndex, endIndex);

  if(startIndex > endIndex) {
    console.log('startIndex > endIndex: ', startIndex, endIndex);

    return searchingTarget;
  }

  const middle = Math.floor((startIndex + endIndex)/2);
  const pivotElem = searchingArrayTarget[middle];

  console.log('pivotElem: index', middle, 'value:', pivotElem);

  if(searchingTarget === pivotElem) {
    console.log('Element found at pivot: ', pivotElem);
    return searchingTarget;
  }

  if(searchingTarget > pivotElem) {
    console.log('Search Right - pivot: ', pivotElem , 'start: ', middle, 'stop:', endIndex);
    return divideAndConquere(searchingTarget, searchingArrayTarget, middle, endIndex);
  } else {
    console.log('Search Left - pivot ', pivotElem , 'start: ',startIndex, 'stop:', middle);
    return divideAndConquere(searchingTarget, searchingArrayTarget, startIndex, middle);
  }

  return -1;
}
console.log('Start...');

console.log('Result :', divideAndConquere(8, inputArr));
```
### Anagram
```
function validAnagram(candidateStr1, candidateStr2){
  // add whatever parameters you deem necessary - good luck!
  if(candidateStr1 === undefined || candidateStr2 === undefined || candidateStr1.length !== candidateStr2.length) {
      return false;
  }
  
  let count1={};
  let count2={};
  
  for (let letter1 of candidateStr1) {
    count1[letter1] = (count1[letter1] || 0) +1;    
  }
  
  for (let letter2 of candidateStr2) {
    count2[letter2] = (count2[letter2] || 0) +1;    
  }

  console.log(count1);
  console.log(count2);

  for (let key in count1) {
      if(!count2.hasOwnProperty(key)) {
       return false;
      }
   
      if(count1[key] !== count2[key]) {
       return false;
      }
   }
   return true;

}

console.log('Result:', validAnagram('bobppp', 'poppb'));
```

### 2024 search

 - implements get lodash function : get(object, 'p.a.t.h');
 - provide function which randomly sleep between min and max
 - thread manager question
 - design system of login from cli
   - 
![image](https://github.com/ah584d/wiki/assets/30211873/eeb83819-98ae-438a-a74a-3dd3d8e35aae)

 - design system of pnc
 - react question
   - ![image](https://github.com/ah584d/wiki/assets/30211873/6ee588fb-3d4d-48c8-9466-3f60149c4190)
   - 
![image](https://github.com/ah584d/wiki/assets/30211873/3e32031d-c5ed-4a50-a99c-470bffbd68c7) 
   - 
![image](https://github.com/ah584d/wiki/assets/30211873/b0dd0a2a-4ee6-4abd-ae6e-23d95e115c86)
   - 
![image](https://github.com/ah584d/wiki/assets/30211873/d580139d-ebc4-43cb-b268-353493bc2ac8)

   - implementation of await time(2000)

```
async function time(delay) {
  await new Promise((resolve) => setTimeout(resolve, delay));
}

// Usage:
await time(2000);


and I did return instead of await which means that the function return immediately the promise without waiting for the timeout

async function time(delay) {
  return new Promise((resolve) => setTimeout(resolve, delay));
}
```

#### BE exercise

You are required to implement a running backend server, exposing a REST API for managing queues of messages.

The REST API:
POST /api/{queue_name}

The body is the message in JSON format.

This will place a new message in the queue named queue_name.

GET /api/{queue_name}?timeout={ms}

Gets the next message from queue_name.
Will return 204 if there’s no message in the queue after the timeout has elapsed.
If a timeout is not specified, a default of 10 seconds should be used.
Bonus: Support running multiple servers on multiple machines, acting as a single logical queue.


solution: https://github.com/ah584d/tb9-homework/tree/main

#### FE exercise
 - explain async process in JS
 - debounce
 - event trigger propagation
 - how useState is implemented
 - implements this hook 
```
// useKeyboard("c", () => console.log("Closed Popup"), [])

import { useEffect } from 'react';

const useKeyboard = (
  keyTyped: string,
  cb: () => void,
  arrayDeps: unknown[]
) => {



  useEffect(() => {
    const runOnEvent = (event: KeyboardEvent) => {
      if (event.key === keyTyped) {
        cb();
      }
    };
    document.addEventListener('keydown', runOnEvent);

    return () => {
      document.removeEventListener('keydown', runOnEvent);
    };
    
  }, arrayDeps);

};

```

 - implement type of TranscationDictionary
```

enum TransactionType {
  PAYMENT,
  DEPOSIT,
  CHARGE,
  REFUND,
  TRANSFER,
  FEE,
}

export type TranscationDictionaryType = Record<
  TransactionType,
  { label: string; icon: SVGProps<unknown>; cb: () => void }
>;

const TranscationDictionary: TranscationDictionaryType = {
  [TransactionType.PAYMENT]: {label:'', icon: SVG, cb: ()=> void },
};
```
 - timer box

```
import React, { FC, useRef, useState } from 'react';

export const TimerBox: FC = () => {
  const [timer, setTimer] = useState<number>(0);
  const initialVal = useRef<number>();

  const intervalRef = useRef<number>();
  return (
    <div style={{ flex: 1 }}>
      <h2>Timer</h2>
      <div>
        <input
          type="text"
          onChange={(event) => {
            initialVal.current = +event.target.value;
            setTimer(0);
          }}
        />
      </div>
      <div>
        <button onClick={startTimer}>Start</button>
      </div>
      <div>{timer}</div>
    </div>
  );

  function startTimer() {
    intervalRef.current = setInterval(() => {
      console.log('DEBUG: ', timer, initialVal.current);
      if (timer < initialVal.current) {
        setTimer((val) => val + 1);
      } else {
        clearInterval(intervalRef.current);
      }
    }, 1000);
  }
};

My solution is wrong.
This is the correct solution

import React, { FC, useRef, useState } from 'react';

export const TimerBox: FC = () => {
  const [timer, setTimer] = useState<number>(0);
  const initialVal = useRef<number>(0);

  const intervalRef = useRef<NodeJS.Timeout>();

  return (
    <div style={{ flex: 1 }}>
      <h2>Timer</h2>
      <div>
        <input
          type="text"
          onChange={(event) => {
            initialVal.current = +event.target.value;
            setTimer(0);
          }}
        />
      </div>
      <div>
        <button onClick={startTimer}>Start</button>
      </div>
      <div>{timer}</div>
    </div>
  );

  function startTimer() {
    if (intervalRef.current) {
      clearInterval(intervalRef.current);
    }

    intervalRef.current = setInterval(() => {
      setTimer((prevTimer) => {
        if (prevTimer < initialVal.current) {
          return prevTimer + 1;
        } else {
          clearInterval(intervalRef.current);
          return prevTimer;
        }
      });
    }, 1000);
  }
};

```
 - promise implemtation

```
/*class Promise {
  constructor(args) {
    this.resolve = this.resolve.bind(this);
  }

  resolve() {
   
  }
}*/

// Section 2
const p = new Promise((resolve) => {
  console.log("action");
  setTimeout(() => resolve(1), 1000);
  // resolve(1); //should work as well
});

p.then((value) => {
  console.log("first print1", value);
    return new Promise((resolve) => {
      setTimeout(() => resolve(value + 2), 1000);
    });
});

// Section 3
/*
.then((value) => {
	console.log('last print1', value);
	return value + 1;
})
*/

my solution

class Promise {
  constructor(args) {
    this.resolve = this.resolve.bind(this);

    this.args = args;
    this.cb = undefined;
    this.arg = undefined;
    this.args(this.resolve);
  }

  resolve(arg) {
    if (this.cb) {
      this.cb(arg);
    } else {
      this.arg = arg;
    }
  }

  then(cb) {
    if (this.arg) {
      cb(this.arg);
    } else {
      this.cb = cb;
    }
  }
}

// Section 2
const p = new Promise((resolve) => {
  console.log("action");
  setTimeout(() => resolve(1), 1000);
  resolve(1);
});

p.then((value) => {
  console.log("first print1", value);
    return new Promise((resolve) => {
      setTimeout(() => resolve(value + 2), 1000);
    });
});

// Section 3
/*
.then((value) => {
	console.log('last print1', value);
	return value + 1;
})
*/
