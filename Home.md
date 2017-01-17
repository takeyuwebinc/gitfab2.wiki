Welcome to the gitfab2 wiki!

## DB

### 確認

```sh
bundle exec ridgepole -c config/database.yml -E development  --apply --dry-run -f db/schemas/Schemafile --enable-foreigner
```

### 適用

```sh
bundle exec ridgepole -c config/database.yml -E development --apply -f db/schemas/Schemafile --enable-foreigner
```

### テスト用

```sh
bundle exec ridgepole -c config/database.yml -E test --apply -f db/schemas/Schemafile --enable-foreigner
```

## Solr

sunspot_rails gem

### Start

```sh
// バックグラウンド
bundle exec rake sunspot:solr:start  // Solrを起動させる
bundle exec rake sunspot:solr:stop   // Solrを停止させる

// フォアグラウンド
bundle exec rake sunspot:solr:run    // Solrを起動させる
```

http://host.name:8984/solr/

### Create Core

```sh
mkdir solr/gitfab2_development
vi solr/gitfab2_development/core.properties
mkdir solr/gitfab2_test
vi solr/gitfab2_test/core.properties
vi solr/solr.xml
```

```
configSet=sunspot
name=gitfab2_development
```

```
configSet=sunspot
name=gitfab2_test
```

```
 <core name="gitfab2_development" instanceDir="." dataDir="gitfab2_development/data"/>
 <core name="gitfab2_test" instanceDir="." dataDir="gitfab2_test/data"/>
```

### Sunspot::Solr::Server::JavaMissing: You need a Java Runtime Environment to run the Solr server

```sh
sudo yum -y install java-1.7.0-openjdk.x86_64
```

## trouble shoot!!

## `incompatible marshal file format` in the view.

```sh
bundle exec rake tmp:clear
```

## メモ

### embeds_many :items

`has_many :items, dependent: :destroy`

### embeds_one :item

`has_one :item, dependent: :destroy`

### embedded_in :parent

`belongs_to :parent`

## reindex

```ruby
classes = Dir.glob('app/models/*.rb').map{|path| path.to_s.match('.+/(.+?).rb')[1].camelize.constantize}.select{|klass|klass.respond_to?(:reindex)}
classes.each do |klass|
  klass.find_each do |obj|
    begin
      obj.index!
    rescue => e
      puts "#{obj.class.name}:#{obj.id}: #{e.message}(#{e.class.name})"
    end
  end
end

```
