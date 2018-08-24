### lmsCliSplit  
____  

<dl>
  <dt>lmsCliSplit</dt>
    <dd>Splits a parameter string into <i>name</i> and <i>value</i> and stores in cli tables.</dd>
</dl>  

____  

**Description**  

    lmsCliSplit parameter  

<ul>
  Splits a parameter string into <i>name</i> and <i>value</i> and stores in cli tables.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>parameter</dt>
      <dd>parameter string to parse in format <i>name=value</i>.</dd>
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

    lmsCliSplit load=testfile
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsCliSplit failed ($errorCode)."
        exit $errorCode
     }


The script above will split the parameter string _load=testfile_ into a parameter with name=_load_ with a value of _testfile_ and stores the result in the cli parameter tables.  

____  

