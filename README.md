**Programming**

1)
```js
function repeatLetters(word, number) {
    if (typeof word !== "string" || typeof number !== "number" || number < 1) {
        throw new Error("Invalid input");
    }

    let result = "";

    for (let i = 0; i < word.length; i++) {
        result += word[i].repeat(number);
    }

    return result;
}

console.log(repeatLetters("Hi", 3));
console.log(repeatLetters("AB", 2));

```


2)

Array
بتسمح اننا نخزن اكتر من عنصر ف متغير واحد وكل عنصر له index نقدر من خلاله نستدعيه




**HTTP & Network**

1)

Client 
المتصفح اللي بنستخدمه من خلاله نقدر نبعد request للسيرفر

Server 
ده الويب سيرفر اللي بيستقبل ال request ويبعت response للمحتوي اللي ال end-user طلبه

End-user
الشخص اللي بيستخدم المتصفح 



2)

HTTP method => Get
لان المتصفح بيطلب من السيرفر يجيب محتوي معين

HTTP status code => 200
ده معناه ان ال request نجح ورجع response




**Databases**

1)
```sql
SELECT name, city
FROM users
WHERE age > 20;
```
