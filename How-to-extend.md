# Prepare
* You need have ruby >=2.6.3

* Clone this repo

`https://github.com/jackieju/abap2ruby.git`

* Clone CPP2Ruby

`cd ..`

`git clone https://github.com/jackieju/CPP2Ruby.git`

`cd abap2ruby`

* Strongly recommend: install syntax highlight for EBNF file(.atg). 

You can download it here [https://github.com/jackieju/abap2ruby/tree/master/ebnf_cocor_syntax_highlight.txt](https://github.com/jackieju/abap2ruby/tree/master/ebnf_cocor_syntax_highlight.txt)

# Case 1: extend WRITE keyword
The abap.code:
<pre>
...
WRITE  SY-ABCDE .
...
</pre>
Please open cocoR/abap.atg, find rule for 'WriteStatement':
<pre>
WriteStatement =  "WRITE" 
    (
        {["AT"] ["/"][number][ "(" (Expression | "*" | "**") ")" ]} [Expression] 
...
 ["DD/MM/YY"|"MM/DD/YY"|"DD/MM/YYYY"|"MM/DD/YYYY"|"DDMMYY"|"MMDDYY"|"YYMMDD"] 
    )  
    "." .
</pre>
If you do nothing, the translator will generate original ABAP code.
<pre>
WRITE  SY-ABCDE 
</pre>

Now Let put some code in abap.atg
<pre>
WriteStatement =   (. param_hash = {} .) "WRITE" 
    (
        {["AT"] ["/"][number][ "(" (Expression | "*" | "**") ")" ]} [Expression] 
         (.
             param_hash["s"] = lus
         .)
          {
...
 ["DD/MM/YY"|"MM/DD/YY"|"DD/MM/YYYY"|"MM/DD/YYYY"|"DDMMYY"|"MMDDYY"|"YYMMDD"] 
    )  
    "." 
  (.
  
  params = []
  param_hash.each{|k,v|
      params.push "#{k}: #{v}"
  }
  src("write(#{params.join(", ")})\n")
  .)
  . 
</pre>
Save abap.atg, and run ./go under cocoR/, will regenerate the translator.
Then run "ruby translate.rb <your abap file>", It will generate ruby code:
<pre>
write(s: ["sy.abcde"])
</pre> 
Done !
