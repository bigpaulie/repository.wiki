# The Searchable Trait
Use the Searchable trait to implement searching functionality into your repository, this will provide you the search method.

```php
class PersonRepository extends AbstractRepository
{
   use Searchable;

    /**
     * @return string
     */
    protected static function getModel(): string
    {
        return Person::class;
    }
}
```

### Search an entity that contains a given term
```php
/** @var PersonRepository $repository */
$repository = new PersonRepository();

/** @var Collection */
$persons->search('Popescu', [
    'name'
], SearchableRepositoryInterface::SEARCH_CONTAINS);
```
### The SQL equivalent 
```sql
SELECT * FROM persons WHERE name LIKE '%Popescu%';
```
### Search an entity that starts with a given term
```php
/** @var PersonRepository $repository */
$repository = new PersonRepository();

/** @var Collection */
$persons->search('Popescu', [
    'name'
], SearchableRepositoryInterface::SEARCH_STARTS_WITH);
```
### The SQL equivalent 
```sql
SELECT * FROM persons WHERE name LIKE '%Popescu';
```
### Search an entity that ends with a given term
```php
/** @var PersonRepository $repository */
$repository = new PersonRepository();

/** @var Collection */
$persons->search('Popescu', [
    'name'
], SearchableRepositoryInterface::SEARCH_ENDS_WITH);
```
### The SQL equivalent 
```sql
SELECT * FROM persons WHERE name LIKE 'Popescu%';
```