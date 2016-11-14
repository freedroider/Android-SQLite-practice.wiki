# Transactions

## Зачем нужны ?

## ACID

### Atomicity (Атомарность)

Атомарность гарантирует, что никакая транзакция не будет зафиксирована в системе частично. Будут либо выполнены **все** её подоперации, либо не выполнено **ни одной**. Если транзакцию не удаётся полностью завершить, результаты всех её до сих пор произведённых действий будут отменены (**rollback**) и система вернётся во «внешне исходное» состояние — со стороны будет казаться, что транзакции и не было. 

Механизм записи данных в случае возникновения ошибки внутри транзакции:

![Atomicity rollback](https://s22.postimg.org/indmb7a6p/7b9ecb6f1a.png)

### Consistency

### Isolation

### Durability

## Использование

```java
SQLiteDatabase database;
database.beginTransaction();
try {
    ...  //Other things with database
    database.setTransactionSuccessful();
} finally {
    database.endTransaction();
}
```