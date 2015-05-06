Writing Spectacles with YAML

## Quickstart

Here is a simple example test to get you started:

```
---
- scenario: Search with Google
  steps: 
  - goto: /

  - expect_elements :
    - "#lst-ib": "search input"     
  - fill_fields:
      - "#lst-ib" : "Tangent Solutions"
  - wait: 5
  - wait_for_element : "#ires"

```

## YAML API 

#### goto

Go to a url (relative to `TEST_DOMAIN`)

```
  goto: /some/url
```

#### expect_elements

Expect the list of elements to exist and be visible on the page

```
- expect_elements :
  - "#selector": "Info about element"   
``` 

#### fill_fields

Fill the provided form field with the provided values. 

```
  - fill_fields:
    - "#selector" : "Text to type into field"
```

#### pdb

Pause the test and allow the user to debug

```
  - pdb
```

#### info

Add some extra info to the generated output

```
  - info: Something interesting happened
```

#### step

Add details about a step 

```
  - step: Do something
```

#### todo

Add a todo note

```
  - todo: I need to do something here
```

#### wait

Wait a number of seconds

```
  - wait: 10
```

#### click

Click on an element

```
  - click: #somebutton
```

#### select 

Select an option from a select list

```
  ... ? 
```

#### select_random

TBD

#### check

Check a radiobox/checkbox

```
  - check: #selector
```

#### uncheck

Uncheck a radiobox/checkbox

```
  - uncheck: #selector
```

#### wait_for_element

Wait for an element to become visible on the page

```
  - wait_for_element: #selector
```

#### wait_for_text

Wait for an text to become visible on the page

```
  - wait_for_text: "Some Text"
```
