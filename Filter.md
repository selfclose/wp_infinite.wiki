
In this Filter, Assume We have 2 models.
* Model Book
* Model Category
* Each book can have one category
* 
More detail, look at [Relation]()

---

## ::find();
Argument: ($id :_int_)<br/>
Return: OOB Object

**Example:**
Get item from Class, Much like ->readAction($id); But It's return object.
```php
$book = \MyProject\Model\Book::find(5);
echo $book->title;
```

For Relation instead return just foreign id, Now Make it return object
```php
class Book
{
   ...
    public function getCategory() {
        return Category::find($this->category_id);
    }
    
    public function setCategory($category_id) {
        $this->category_id = $category_id;
    }
}
```
And when display, You can call column from foreign key
```php
$book = new Book();
echo $book->getCategory()->name;
```

---

### ::findBy();
Argument: ($column :_string_, $operator :_string_, $keyword :_string_, $reversed :_bool_, $limit :_int_)<br/>
Return: OOB Object

```php
$categories = \MyProject\Model\Category::findBy('name', '=', 'science');
foreach ($categories as $category) {
    echo $category->name;
}
```

---
### ::findLike();
Argument: ($column :_string_, $keyword :_string_, $reversed :_bool_, $limit :_int_)
Return: OOB Object
It's will find item with

```php
$categories = \MyProject\Model\Category::findLike('name', 'di');
foreach ($categories as $category) {
    echo $category->name . ', ';
}
```
Output: of 'di' : Encyclope**di**as, **Di**ctionaries, **Di**aries,<br/>
Output of 'di%' : **Di**ctionaries, **Di**aries,<br/>
Output of '%di' : 

---

