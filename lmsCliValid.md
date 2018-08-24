### lmsCliValid  
____  

<dl>
  <dt>lmsCliValid</dt>
    <dd>Returns 0 if the parameter name is valid, 1 if not.</dd>
</dl>  

____  

**Description**  

    lmsCliValid cliParameterName  

<ul>
  Returns 0 if the parameter name is valid, 1 if not.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>cliParameterName</dt>
      <dd>parameter name to be validated.</dd>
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

    lmsCliValid "load"
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsCliValid failed ($errorCode)."
        exit $errorCode
     }


The script above will lookup the parameter "load" and return a 0 if it exists, 1 if not.  

____  

