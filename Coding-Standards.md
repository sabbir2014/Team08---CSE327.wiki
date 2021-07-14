# Coding Standards: (PHP)

## 1. Naming Conventions:



### 1.1 Variable Name:

---

Variable names should use all lower case letters. Use '\_' as separators while naming variables. All variables must be prefixed with a leading dollar sign ($).

Example:

> $customer_name, $product_name, $price etc.

Boolean type variables should start with is/has/have.

Example:

> $is_empty, $is_full etc.

### 1.2 Constant Name:

---

Class constants **must** be declared in all upper case with underscores '\_' as seperators.

Example:

> $MAX_AMOUNT, $FINAL_LIST etc.

### 1.3 Method Name:

---

Method name should follow **Camel Casing**. The opening brace should go on its own line and the closing brace should go on the next line. There should not be any space after the opening parenthesis and also there should not be a space before the closing parenthesis.

Example:

```PHP
public function add sum($arg1, $arg2, $arg3)

{

}
```

### 1.4 Class Name:

---

Class name should follow **Pascal Casing** naming convention. Opening brace for the class should go on its own line and the closing brace should go on the next line after the body end.

Extends and Implements keywords must be declared on the same line.

```PHP
class ClassName extends Parent implements AbstractClass
{
    //properties, methods, constants.
}
```

### 1.5 Property Name:

---

Property names should not be prefixed with an underscore to define access modifiers.

Example:

```PHP
class ClassName
{
    private $product_name = null;
}
```
### 1.6 Package and Module names:

---

Package and module names should be concise and must be in lower case. Use '\_' as separators if needed.

Example:

> package_name.

## 2. Control Structures:

### 2.1 if, elseif, else:

---

An if statement structure should follow the given below example. Note all the positioning of parenthesis, spaces and braces; elseif and else should be on the same line as the closing brace from the previous body.

```PHP
if ($expr1) {
    // if body
} elseif ($expr2) {
    // elseif body
} else {
    // else body;
}
```

### 2.2 switch, case:

---

A switch case structure should look like the following. Note all the positioning of parenthesis, spaces and braces. Case statement must be indented once from the switch. Break statement should be indented at the same level as the case body.

Example:

```PHP
switch ($expr) {
    case 0:
        echo 'First case, with a break';
        break;
    case 1:
        echo 'Second case, which falls through';
        // no break
    case 2:
    case 3:
    case 4:
        echo 'Third case, return instead of break';
        return;
    default:
        echo 'Default case';
        break;
}
```

### 2.3 while, do while:

---

A while statement should look like the following. Note all the positioning of parenthesis, spaces and braces.

Example:

```PHP
while ($expr) {
    // structure body
}
```

A do while statement should look like the following. Note all the positioning of parenthesis, spaces and braces.

Example:

```PHP
do {
    // structure body;
} while ($expr);
```

### 2.4 for:

---

A for statement should look like the following. Note all the positioning of parenthesis, spaces and braces.

Example:

```PHP
for ($i = 0; $i < 10; $i++) {
    // for body
}
```

### 2.5 foreach:

---

A foreach statement should look like the following. Note all the positioning of parenthesis, spaces and braces.

Example:

```PHP
foreach ($iterable as $key => $value) {
    // foreach body
}
```

### 2.6 try, catch:

---

A try catch block should look like the following. Note all the positioning of parenthesis, spaces and braces.

Example:

```PHP
try {
    // try body
} catch (FirstExceptionType $e) {
    // catch body
} catch (OtherExceptionType $e) {
    // catch body
}
```

## 3. Indentation:

Code must follow an indent of 4 spaces and must not use tabs for indenting.
# Coding Standards: (CSS)

## 1. Formatting



### 1.1 Indentations:

---

Rules should be indented in one tab.

Example:

```CSS
.example {
               color: #000;
               font-weight: 600;
               text-transform: capitalize;
}
```

### 1.2 Quotation:

---

Single quotes must be used in all CSS declarations.

Example:

```CSS
body {
               height: 100%;
               overflow: hidden;
               position: relative;
               font-family: ‘Kumbh Sans, Sans-serif’;
               background: url(‘images/background.png’) no-repeat 0 0;
}
```

### 1.3 Property Format

---

Each property must be on its own line and indented one level. There should be no space before the colon and one space after. All properties must end with a semicolon.

Example:

```CSS
.example {
                background: black;
                color: #fff;
}

```

## Naming Convention:



All ids, classes and attributes must be lowercase with hyphens used for separation.

Example:

> .dataset-list { }

# Coding Standard: (HTML)

## Styling and Coding Conventions:

---

- Elements name should not be a mixture of uppercase and lowercase letters. It should follow only lowercase letters.

Example:

```HTML
<body>
    <p>
    North South University is a private educational institution. It follows a lot of guidelines.
    </p>
</body>
```

- Attributes and tags need to be in lowercase form.

Example:

```HTML
<a href="http://www.northsouth.edu/>Visit our NSU website</a>
```

- Attribute’s values must be in double or single quoted form.

Example:

```Html
 <input type="text">
```

- Close the elements.

Example:

```Html
<body>
    <p>
    North South University is a private educational institution. It follows a lot of guidelines.
     </p>
</body>

```

- Declaration of the document type at the top is a must.

Example:

```HTML
 <!DOCTYPE html>
```

- Should follow the rule of giving a title. Title makes it easier to search or browse.

Example:

```html
<title>North South University</title>
```

- For a convenience, must avoid writing long lines and make it easier to read.