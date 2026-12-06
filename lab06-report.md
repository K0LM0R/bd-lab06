# Лабораторна робота 6. Робота з СУБД MongoDB та реалізація операцій

## Загальна інформація

**Здобувач освіти:** Морозюк Микола Вікторович  
**Група:** ІПЗ-32  
**Обраний рівень складності:** 2

## Виконання завдань


### Рівень 1

#### 1. Перевірка встановлення

```javascript
db.version(); db.runCommand({ping:1})
```

Пояснення: MongoDB Community 7.0.14 та mongosh встановлено.

![Результат запиту 1](q01.png)

#### 2. Створення колекцій (books з валідацією $jsonSchema)

```javascript
db.createCollection("books", { validator: { $jsonSchema: { bsonType: "object", required: ["title","author","publication_year"],
  properties: { title:{bsonType:"string"}, author:{bsonType:"string"}, publication_year:{bsonType:"int",minimum:1000}, pages:{bsonType:"int",minimum:1},
  genres:{bsonType:"array",items:{bsonType:"string"}}, available:{bsonType:"bool"} } } } });
db.createCollection("authors"); db.createCollection("users");
db.getCollectionNames()
```

![Результат запиту 2](q02.png)

#### 3. Заповнення authors (10 документів)

```javascript
db.authors.insertMany([
 {name:"Тарас Шевченко",birth_year:1814,death_year:1861,nationality:"український",biography:"Найвідоміший український поет, письменник, художник"},
 {name:"Леся Українка",birth_year:1871,death_year:1913,nationality:"український",biography:"Видатна українська письменниця, поетеса"},
 {name:"Іван Франко",birth_year:1856,death_year:1916,nationality:"український",biography:"Письменник, поет, публіцист, перекладач"},
 {name:"Михайло Коцюбинський",birth_year:1864,death_year:1913,nationality:"український",biography:"Український письменник-модерніст"},
 {name:"Панас Мирний",birth_year:1849,death_year:1920,nationality:"український",biography:"Український письменник-реаліст"},
 {name:"Григорій Квітка-Основ'яненко",birth_year:1778,death_year:1843,nationality:"український",biography:"Засновник новітньої української прози"},
 {name:"Василь Стефаник",birth_year:1871,death_year:1936,nationality:"український",biography:"Письменник-новеліст"},
 {name:"Ольга Кобилянська",birth_year:1863,death_year:1942,nationality:"український",biography:"Письменниця, представниця модернізму"},
 {name:"Юрій Андрухович",birth_year:1960,nationality:"український",biography:"Сучасний письменник, поет, перекладач"},
 {name:"Сергій Жадан",birth_year:1974,nationality:"український",biography:"Сучасний поет і прозаїк з Харкова"}
]);
db.authors.countDocuments()
```

![Результат запиту 3](q03.png)

#### 4. Заповнення books (10 документів, вкладені документи та масиви)

```javascript
db.books.insertMany([
 {title:"Кобзар",author:"Тарас Шевченко",publication_year:NumberInt(1840),pages:NumberInt(320),genres:["поезія"],available:true,publisher:{name:"Дніпро",city:"Київ"},rating:4.9},
 {title:"Лісова пісня",author:"Леся Українка",publication_year:NumberInt(1911),pages:NumberInt(160),genres:["драма","поезія"],available:true,publisher:{name:"Основи",city:"Київ"},rating:4.8},
 {title:"Захар Беркут",author:"Іван Франко",publication_year:NumberInt(1883),pages:NumberInt(280),genres:["роман","історичний"],available:false,publisher:{name:"Фоліо",city:"Харків"},rating:4.5},
 {title:"Тіні забутих предків",author:"Михайло Коцюбинський",publication_year:NumberInt(1911),pages:NumberInt(150),genres:["повість"],available:true,publisher:{name:"Дніпро",city:"Київ"},rating:4.7},
 {title:"Хіба ревуть воли, як ясла повні?",author:"Панас Мирний",publication_year:NumberInt(1880),pages:NumberInt(512),genres:["роман","реалізм"],available:true,publisher:{name:"Основи",city:"Київ"},rating:4.6},
 {title:"Маруся",author:"Григорій Квітка-Основ'яненко",publication_year:NumberInt(1834),pages:NumberInt(96),genres:["повість"],available:true,publisher:{name:"Фоліо",city:"Харків"},rating:4.2},
 {title:"Камінний хрест",author:"Василь Стефаник",publication_year:NumberInt(1900),pages:NumberInt(88),genres:["новела"],available:false,publisher:{name:"Основи",city:"Київ"},rating:4.4},
 {title:"Земля",author:"Ольга Кобилянська",publication_year:NumberInt(1902),pages:NumberInt(240),genres:["повість","модернізм"],available:true,publisher:{name:"Фоліо",city:"Харків"},rating:4.3},
 {title:"Рекреації",author:"Юрій Андрухович",publication_year:NumberInt(1992),pages:NumberInt(200),genres:["роман","постмодернізм"],available:true,publisher:{name:"Критика",city:"Київ"},rating:4.1},
 {title:"Ворошиловград",author:"Сергій Жадан",publication_year:NumberInt(2010),pages:NumberInt(384),genres:["роман"],available:true,publisher:{name:"Фоліо",city:"Харків"},rating:4.6}
]);
db.books.countDocuments()
```

![Результат запиту 4](q04.png)

#### 5. Заповнення users (10 документів)

```javascript
db.users.insertMany(Array.from({length:10},(_, i)=>({username:"reader"+(i+1),email:"reader"+(i+1)+"@example.com",age:20+i*3,address:{city:["Київ","Львів","Луцьк","Харків","Одеса"][i%5]},borrowed:i%3===0?["Кобзар"]:[],registered:new Date(2024,i,5)}))).insertedCount
```

![Результат запиту 5](q05.png)

#### 6. CRUD: вставка одного документа та пошук

```javascript
db.books.insertOne({title:"Інтермецо",author:"Михайло Коцюбинський",publication_year:NumberInt(1908),pages:NumberInt(60),genres:["новела"],available:true,rating:4.0});
db.books.find({rating:{$gte:4.6}},{title:1,author:1,rating:1,_id:0}).toArray()
```

![Результат запиту 6](q06.png)

#### 7. CRUD: логічні оператори у пошуку

```javascript
db.books.find({$and:[{available:true},{pages:{$lt:200}}]},{title:1,pages:1,_id:0}).toArray()
```

![Результат запиту 7](q07.png)

#### 8. CRUD: оновлення полів

```javascript
db.books.updateOne({title:"Інтермецо"},{$set:{available:false},$inc:{pages:NumberInt(2)}});
db.books.updateMany({"publisher.city":"Харків"},{$set:{"publisher.region":"Харківська"}});
db.books.find({title:"Інтермецо"},{title:1,available:1,pages:1,_id:0}).toArray()
```

![Результат запиту 8](q08.png)

#### 9. CRUD: видалення за умовою

```javascript
db.books.deleteOne({title:"Інтермецо"});
db.books.countDocuments()
```

![Результат запиту 9](q09.png)

#### 10. Три індекси

```javascript
db.books.createIndex({title:1});
db.books.createIndex({publication_year:-1});
db.books.createIndex({genres:1});
db.books.getIndexes().map(i=>i.name)
```

![Результат запиту 10](q10.png)

#### 11. Порівняння швидкості: без індексу й з індексом (executionStats)

```javascript
db.big.drop();
db.big.insertMany(Array.from({length:200000},(_, i)=>({n:i,k:"key"+(i%5000),v:Math.random()})));
let a=db.big.find({k:"key777"}).explain("executionStats").executionStats;
print("БЕЗ індексу: stage=COLLSCAN, документів переглянуто:",a.totalDocsExamined,", мс:",a.executionTimeMillis);
db.big.createIndex({k:1});
let b=db.big.find({k:"key777"}).explain("executionStats").executionStats;
print("З індексом: документів переглянуто:",b.totalDocsExamined,", мс:",b.executionTimeMillis);
```

Пояснення: 200 000 документів: індекс зменшує кількість переглянутих документів з 200000 до 40.

![Результат запиту 11](q11.png)


### Рівень 2

#### 12. Складні запити: $and, $or, $in, $regex

```javascript
db.books.find({$or:[{genres:{$in:["роман","новела"]}},{title:{$regex:/^Л/i}}],$and:[{publication_year:{$gt:1880}}]},{title:1,genres:1,publication_year:1,_id:0}).toArray()
```

![Результат запиту 12](q12.png)

#### 13. Агрегація: кількість книг за видавництвом

```javascript
db.books.aggregate([{$group:{_id:"$publisher.name",books:{$sum:1}}},{$sort:{books:-1}}]).toArray()
```

![Результат запиту 13](q13.png)

#### 14. Агрегація: середній рейтинг і кількість сторінок за жанрами

```javascript
db.books.aggregate([{$unwind:"$genres"},{$group:{_id:"$genres",avg_rating:{$avg:"$rating"},avg_pages:{$avg:"$pages"},n:{$sum:1}}},{$sort:{avg_rating:-1}},{$limit:6}]).toArray()
```

![Результат запиту 14](q14.png)

#### 15. Складений (compound) індекс

```javascript
db.books.createIndex({"publisher.city":1,rating:-1});
db.books.find({"publisher.city":"Київ"}).sort({rating:-1}).explain("executionStats").queryPlanner.winningPlan.inputStage.indexName
```

![Результат запиту 15](q15.png)

#### 16. Текстовий індекс і пошук $text

```javascript
db.authors.createIndex({biography:"text",name:"text"});
db.authors.find({$text:{$search:"поет"}},{name:1,_id:0}).toArray()
```

![Результат запиту 16](q16.png)

#### 17. $lookup: книги з даними автора (аналог JOIN)

```javascript
db.books.aggregate([{$lookup:{from:"authors",localField:"author",foreignField:"name",as:"author_info"}},{$unwind:"$author_info"},{$project:{_id:0,title:1,author:1,born:"$author_info.birth_year"}},{$limit:5}]).toArray()
```

![Результат запиту 17](q17.png)

#### 18. Представлення (view) для доступних книг

```javascript
db.createView("available_books","books",[{$match:{available:true}},{$project:{_id:0,title:1,author:1,publication_year:1}}]);
db.available_books.find().limit(5).toArray()
```

![Результат запиту 18](q18.png)


## Висновки

Встановлено MongoDB 7.0, створено базу library із трьома колекціями, виконано CRUD, індексування (одиночні, складений, текстовий), агрегації, $lookup та представлення; показано виграш індексу на 200 тис. документів.

**Самооцінка**: 4

**Обґрунтування**: виконано рівні 1 і 2; рівень 3 не виконувався.
