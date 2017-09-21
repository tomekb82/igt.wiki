### @OneToOne

- jeżeli dodamy w dwóch encjach to musimy zdefiniować stronę właściciela (mappedBy)

```
@OneToOne(mappedBy="address")
```


### @OneToMany

- Hibernate domyślnie tworzy tabelę pośredniczącą jezeli nie dodamy @JoinColumn
```
@OneToMany
@JoinColumn(name = 'customer_id')
```

### @ManyToMany

- Hibernate domyślnie tworzy dwie tabele łączące - należy dodać właściciela relacji(mappedBy)


### Lazy Loading

- dotyczy kolekcji oraz Blob

### Problem N+1

- np. pobiera użytkowników ich adresy (n+1) dla relacji @OneToMany (user -> addresses)

- rozwiązania problemy n+1: 

**1. batchowanie (n+1)/10**

```
@OneToMany
@BatchSize(size = 10)
```

**2. joiny**

```
select disctinct u from User u JOIN FETCH u.addresses
```

### Problem z save

- z powodów wydajnościowych lepiej używać persist do dodawania nowych elementów (nie trzeba robić dodatkowego sprawdzenia (SELECT) co robi merge czy obiekt juz istnieje)

- persist() - encja przekazana do metody persist jest zwracana jako encja **zarządzalna**, to co przekazalismy staje sie zarzadzane (nic nie zwraca)

- merge() - encja przekazana do metody mergejest zwracany **obiekt nie jest encją**, zwraca kopie

### Optimistic Locking

- @Version

### Identity - equals(), hasCode()

- jeżeli id nie przypisujemy ręcznie (a w 99% tak nie robimy) to trzeba funkcje oprzec na losowym uuid:

```
private String uuid = UUID.randomUUID().toString();

public int hashCode(){
   return Objects.hash(uuid);
}

public boolean equals(Object that){
  return this == that || that instanceof BaseEntity
         && Objects.equals(uuid, ((BaseEntity) that).uuid);

}
```
- nie używać pola uuid jako @Id


### Caching

sa **3 poziomy Cache'a w hibernate**

- **L1** - sesyjny(EntityManager cache/Session cache), cache transakcyjny(działa per transakcja)

problem z flushe'em

zrzucany do bazy danych tylko gdy wykonamy flush() tego cache'a

dostepne **4 flash modes** w hibernate: manual, commit, auto, always

- **L2** - działa na poziomie kontekstu persystencji

problem z klastrowaniem: jezeli klastry nie moga gadac i wymieniac ze soba infomacji, dzialania rozproszonym cache'em 

- **QueryCache** - cacheuje zapytanie z parametrami, zwraca liste id'ków encji (wymaga L2)


### HQL injection

- należy bindować parametry - używać bindingParmater i setParameter bo i tak daje sie wtrzykiwac 

```
String hqlQuery = "SELECT p from Product p where p.category = '" + cat + "'";
```

### DynamicUpdates - dynamiczne updaty

- wysyłac zapytaniami tylko to co się zmieniło

```
@DynamicUpdate - nieaktualizuj jezeli jakies duze kolekcje sie nie zmieniaja w ogole

@DynamicInsert - nie pojdzie do bazy to co jest nullami
```



