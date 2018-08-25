### lmsDynaActive  
____    

<dl>
  <dt>lmsDynaActive</dt>
    <dd>Return the current number of registered arrays.</dd>
</dl>  

____  

**Description**  

    lmsDynaActive count  

<ul>
  Location to put the number of active arrays.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>count</dt>
      <dd>Location to put the number of active arrays.</dd>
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

    declare count
    
    lmsDynaActive count
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsDynaActive failed ($errorCode)."
        exit $errorCode
     }


The script above will return the number of registered dynamic arrays.  

____  

