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
