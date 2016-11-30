Welcome to the gitfab2 wiki!

## DB

### 確認

```
bundle exec ridgepole -c config/database.yml -E development  --apply --dry-run -f db/schemas/Schemafile --enable-foreigner
```

### 適用

```
bundle exec ridgepole -c config/database.yml -E development --apply -f db/schemas/Schemafile --enable-foreigner
```

### テスト用

```
bundle exec ridgepole -c config/database.yml -E test --apply -f db/schemas/Schemafile --enable-foreigner
```

