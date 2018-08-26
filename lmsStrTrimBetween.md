### lmsStrTrimBetween  
____  

<dl>
  <dt>lmsStrTrimBetween</dt>
    <dd>Trim leading chars and trailing chars and multiple chars between strings</dd>
</dl>  

____  

**Description**  

    lmsStrTrimBetween string result 

<ul>
  Trim leading chars and trailing chars and multiple chars between strings.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>string</dt>
      <dd>string to trim</dd>
    <dt>result</dt>
      <dd>(optional) trimmed string</dd>
      <dd>if not provided, string is stored in global variable <b>lmsstr_Trimmed</b></dd>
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

    declare string="  a string with   enclosed  blanks  "
    declare result=""
    
    lmsStrTrimBetween "${string}" result
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsStrTrim failed ($errorCode)."
        exit $errorCode
     }
     
     echo $result


The script above will output (without the quotes):

    "a string with enclosed blanks"

____  

