# Transactions

## Зачем нужны ?

## ACID

### Atomicity (Атомарность)

Атомарность гарантирует, что никакая транзакция не будет зафиксирована в системе частично. Будут либо выполнены **все** её подоперации, либо не выполнено **ни одной**. 

![Atomicity rollback](https://s21.postimg.org/ildztyltz/508e8c1948.png)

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