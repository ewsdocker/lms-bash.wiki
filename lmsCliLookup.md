### lmsCliLookup  
____  

<dl>
  <dt>lmsCliLookup</dt>
    <dd>Lookup the parameter and set the option name.</dd>
</dl>  

____  

**Description**  

    lmsCliLookup cliParameterName OptionName  

<ul>
  Lookup the parameter and set the option name.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>cliParameterName</dt>
      <dd>parameter name</dd>
    <dt>OptionName</dt>
      <dd>location to place the option name (returned value)</dd>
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

    declare value=""
    
    lmsCliLookup "name" value
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsCliLookup failed ($errorCode)."
        exit $errorCode
     }


The script above will lookup the parameter "name" and return the value of the parameter in the variable **value**.  

____  

