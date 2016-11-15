**Transaction** это группа последовательных операций с БД, которая либо выполняется полностью (все операции), либо не выполняется вообще. 

В дальнейшем, ситуацию в которой transaction выполнилась успешно будем называть **Successful**, а ту, которая закончилась с ошибкой - **Rollback**.

## Пример
Можем вспомнить такой замечательный сервис как kickstarter. 
Предположим что за месяц мы хотим собрать 1000$ на установку лавочки в парке Горького на благо города и всех харьковчан. 

Пример **Successful** transaction: 
 
1. Описали проект, установили сроки и указали необходимую сумму для реализации проекта
2. Мы собрали сумму указанную сумму к сроку
3. Получили необходимую сумму от kickstarter
4. Установили лавочку в парке Горького **SUCCESS**
 
Пример **Rollback** transaction: 
 
1. Описали проект, установили сроки и указали необходимую сумму для реализации проекта
2. Спонсоров мало и мы не успеваем собрать указанную сумму к сроку
3. Деньги возвращаются спонсорам **ROLLBACK**

## ACID
**ACID** это набор **требований**, которыми должна обладать транзакционная система, для обеспечения более стабильной, надежной и предсказуемой работы.

### Atomicity (Атомарность)

Атомарность гарантирует, что никакая transaction не будет зафиксирована в системе частично. Будут либо выполнены **все** её подоперации, либо не выполнено **ни одной**. Если transaction не удаётся полностью завершить, результаты всех её до сих пор произведённых действий будут отменены (**rollback**) и система вернётся в исходное состояние — со стороны будет казаться, что транзакции и не было. 

### Consistency (Согласованность)

Transaction переводит базу данных из одного согласованного (целостного) состояния в другое согласованное (целостное) состояние. Внутри transaction согласованность базы данных может нарушаться.

### Isolation (Изолированность)

Transaction разных пользователей не должны мешать друг другу (например, как если бы они выполнялись строго по очереди). 

### Durability (Долговечность)

Если транзакция выполнена, то результаты ее работы должны сохраниться в базе данных, даже если в следующий момент произойдет сбой системы, наступит Апокалипсис или Никита зарелизит флэш.

##Android
При работе с transactions, важно понимать, что каждая transaction имеет следующий lifecycle:

Ситуация **Rollback**

![Rollback transaction](https://s17.postimg.org/4oexofqxr/7b9ecb6f1a.png)

Ситуация **Successful**
![Successful transaction](https://s15.postimg.org/yzsy19tm3/21ab66734a.png)

###Общий синтаксис

```java
private SQLiteDatabase database;

...
database.beginTransaction();
try {
    ...  //Other things with database, read/insert/update/delete in loop
    database.setTransactionSuccessful();
} finally {
    database.endTransaction();
}
```

###Открытие transaction

###Выполнение подопераций

###Закрытие transaction

## Transactions в SQLite
Transaction **дорогостоящий** механизм обеспечения стабильной, целостной и предсказуемой работы БД. По умолчанию для транзакции создается файл (так называемый journal) и операции транзакции записываются сначала в него, по окончанию транзакции данные файла 'сливаются' в файл БД (.sqlite), а .journal чистится, удаляется, либо забивается '0' в зависимости от выбранного режима работы (по умолчанию - удаляется).

В SQLite **любое** изменение в БД делается через transactions. Это означает, что transaction либо будет создано **явно** (объявление transaction в коде ручками), либо **неявно**.
И каждый раз, когда будет производится, запись:

```java

database.insert(TABLE_NAME, null, contentValues);

```
по факту будет упаковываться в transaction и на выходе получим:
```SQL
BEGIN TRANSACTION;
INSERT ...
END TRANSACTION;
```

В связи с этим, при INSERT/DELETE/UPDATE большого количества записи данных будет создано огромное количество транзакций  и могут возникнуть различные проблемы производительности, времени выполнения и т.д. Как следствие запись будет производится очень долго. Для **решения** этой проблемы необходимо самому следить за созданием транзакций. 

## Code blocks

### Insert list of data (Legacy)

```java
private SQLiteDatabase database;

...
public void insertData(List<Data> data) {
    database.beginTransaction();
    try {
        for(Data objectData : data) {
             database.insert(TABLE_NAME, null, data.toContentValues());
        }
        database.setTransactionSuccessful();
    } finally {
        database.endTransaction();
    }
}
```

### Insert list of data (Statement)
```java
private SQLiteDatabase database;

...
public void insertData(List<Data> data) {
    SQLiteStatement insertDataStatement = database.compileStatement(SOME_STATEMENT);
    database.beginTransaction();
    try {
        for(Data objectData : data) {
            insertDataStatement.bindLong(data.getId());
            ... // Other bindings
            insertDataStatement.executeInsert();
            insertDataStatement.clearBindings();
        }
        database.setTransactionSuccessful();
    } finally {
        database.endTransaction();
    }
}
```
