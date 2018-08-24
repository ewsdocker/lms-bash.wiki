### lmsClinCurrent  
____  

<dl>
  <dt>lmsClinCurrent</dt>
    <dd>Maps the current iterator key to the cli command name and value.</dd>
</dl>  

____  

**Description**  

    lmsClinCurrent node value name  

<ul>
  Maps the current iterator key to the cli command name and value.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>node</dt>
      <dd>the name of the cli command node</dd>
    <dt>value</dt>
      <dd>location to store the value at the mapped iterator key</dd>
    <dt>name</dt>
      <dd>location to store the iterator key</dd>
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

    declare value
    declare key
    
    lmsClinCurrent "load" value key
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsClinCurrent failed ($errorCode)."
        exit $errorCode
     }


The script above will map the parameter name _load_ to an iterator _key_, and returns the iterator key and the value from the cli parameter table.  

____  

