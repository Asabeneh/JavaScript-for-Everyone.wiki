## You can use google just to get an idea. Try to avoid copy paste solutions.
1. Use the names array of the students who you have been introduced today. 
   1. Write a function called greetStudents, which take an array of names. Use your function to greet all the your classmates.

```js
const names = [
'Pradip',
'Van',
'Thanh',
'Thanh',
'Ca',
'Joshua',
'Devendra',
'Anzhelika'
]
console.log(greetStudents(names))
    Hi Angelica, nice to meet you. I am Asabeneh. Welcome to Integrify.
    ...
```
      1. Write a function called greet which take name and role as parameters. Use your function to greet all the your classmates.

```js
console.log(greet('Asabeneh', 'teacher'))
    Hi Angelica, nice to meet you. I am Asabeneh and I am a teacher here at Integrify. Welcome to Integrify.
console.log(greet('Van'))
    Hi Angelica, nice to meet you. I am Van and I am a student here at Integrify. Welcome to Integrify
console.log(greet('Joshua'))
    Hi Angelica, nice to meet you. I am Joshua  and I am a student here at Integrify. Welcome to Integrify
```

2. Extract the numbers and calculate the total annual income of the person from the following text. ‘He earns 5000 euro from salary per month, 15000 euro annual bonus, 10000 euro online courses per month.’
3. In English language some words come more often than others to a sentence. Write a function called **_mostFrequentWords_** it takes a sentence or a paragraph as a parameter and return an array of objects. The object key is the word and its number of occurrence is the value. What are the ten most frequent words in a sentence or a paragraph of an English language. 
   ```js
      console.log(mostFrequentWords(paragraph))
   ```
4. Write a function called sumOfNumbers. It takes unlimited number of integers as parameters and it returns the sum.

   1. Implement this function using function declaration
   2. Implement this function using arrow function

5. Write a function called stat which calculate mean, median and range of an array.
```js
     const numbers = [80, 85,70, 90, 65, 90, 80];
     stat(numbers).mean()
     stat(numbers).median()
     stat(numbers).range()
```
6. A junior developer structure student name, skills and score in array of arrays which may not easy to read. Destruction the following array name to name, skills array to skills, scores array to scores, JavaScript score to jsScore and React score to reactScore variable.
   ```js
     const student = ['David', ['HTM', 'CSS', 'JS', 'React'], [98, 85, 90, 95]]
     console.log(name, skills, scores, jsScore, reactScore)
     console.log(jsScore, reactScore)

   ```
7. Write a function called convertArrayToObject which can convert the array to a structured object.

  ```js
      const students = [
          ['David', ['HTM', 'CSS', 'JS', 'React'], [98, 85, 90, 95]],
          ['John', ['HTM', 'CSS', 'JS', 'React'], [85, 80, 85, 80]]
        ]

      console.log(convertArrayToObject(students))
      [
        {
          name: 'David',
          skills: ['HTM','CSS','JS','React'],
          scores: [98,85,90,95]
        },
        {
          name: 'John',
          skills: ['HTM','CSS','JS','React'],
          scores: [85, 80,85,80]
        }
      ]
  ```
7. Copy the student object to newStudent without mutating the original object. In the new object add the following ?

   1. Add Bootstrap with level 8 to the front end skill sets
   2. Add Express with level 9 to the back end skill sets
   3. Add SQL with level 8 to the data base skill sets
   4. Add SQL without level to the data science skill sets

  ```js

      const student = {
        name: 'David',
        age: 25,
        skills: {
          frontEnd: [
            { skill: 'HTML', level: 10 },
            { skill: 'CSS', level: 8 },
            { skill: 'JS', level: 8 },
            { skill: 'React', level: 9 }
          ],
          backEnd: [
            { skill: 'Node',level: 7 },
            { skill: 'GraphQL', level: 8 },
          ],
          dataBase:[
            { skill: 'MongoDB', level: 7.5 },
          ],
          dataScience:['Python', 'R', 'D3.js']
        }
      }

    ```
   The copied object output should look like this:
  ```js
      {
      name: 'David',
      age: 25,
      skills: {
        frontEnd: [
          {skill: 'HTML',level: 10},
          {skill: 'CSS',level: 8},
          {skill: 'JS',level: 8},
          {skill: 'React',level: 9},
          {skill: 'BootStrap',level: 8}
        ],
        backEnd: [
          {skill: 'Node',level: 7},
          {skill: 'GraphQL',level: 8},
          {skill: 'Express',level: 9}
        ],
        dataBase: [
          { skill: 'MongoDB',level: 7.5},
          { skill: 'SQL',level: 8}
        ],
        dataScience: ['Python','R','D3.js','SQL']
      }
    }

  ```
8.  The following are two different questions:

    1. 'Facebook, Google, Microsoft, Apple, IBM,Oracle, Amazon'. This string contains big IT companies. Write a function called companiesWithTwoOs check if the company has two os are return an array containing the companies.

    2. Find out which letter is used many times as initial for a country name from the [countries](https://github.com/Asabeneh/JavaScript-for-Everyone/blob/master/data/countries.js) array (eg. Finland, Fiji, France etc)
    3. Write the function called tenMostSpokenLanaguages, it takes the [countries](https://github.com/Asabeneh/JavaScript-for-Everyone/blob/master/data/countries-obj.js)object and return the array of objects. The language is key and value is the number of places the language is spoken.


9.  Make a function called add which give truthy value when add(a, b) === add(a)(b)
    ```js
        console.log(add(2,3)) //5
        console.log(add(2)(3)) //5 
        console.log(add(2,3) === add(2)(3)) // true
    ```
10.  Write a function called checkDataTypes it takes an array and a data type. It returns true if all the array items are the same data types.
    
```js
      const numbers = [1,3,4]
      const names = ['Asab', 'Eyob'];
      const bools = [true, false, true, true, false]
      const mixedData = ['Asab', 'JS', true, 2019, {name:'Asab', lang:'JS'}]
      const object = [{name:'Asab', lang:'JS'}]
      console.log(checkDataTypes(numbers, 'number')) // true
      console.log(checkDataTypes(numbers, 'string')) // false
      console.log(checkDataTypes(names, 'string')) // true
      console.log(checkDataTypes(bool, 'boolean')) // true
      console.log(checkDataTypes(mixedData, 'boolean')) // false
      console.log(checkDataTypes(obj, 'object')) // true
```
