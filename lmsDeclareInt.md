### lmsDeclareInt  
____  

<dl>
  <dt>lmsDeclareInt</dt>
    <dd>Creates a global integer variable and sets it's value.</dd>
</dl>  

____  

**Description**  

    lmsDeclareInt name content  

<ul>
  Creates a global integer variable and sets it's value.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>name</dt>
      <dd>name of global integer variable</dd>
    <dt>content</dt>
      <dd>value to set</dd>
  </dl>
</ul>  

____  

**Returns**  

<ul>
  <dl>
    <dt>lmsResult</dt>
      <dd>0 = no errors<br>
          non-zero = error code</dd>
  </dl>
</ul>  

____  

**Example(s)**  

    lmsDeclareInt "counter" 22
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsDeclareInt failed ($errorCode)."
        exit $errorCode
     }


The script above will create a global integer variable name _counter_, initialized to a value _22_.  

____  

