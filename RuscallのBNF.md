BNF

```
:program       := {:stmt} :skip_many
:stmt          := :skip_many (
                        :infix |
                        :def_func |
                        :dec_func |
                        :exturn_dec_func |
                        :struct
                   ) :skip_many ';'
:struct        := 'struct' :skip_many :upper_id :skip_many :ty_tuple | :struct_record
:struct_record := '{' :skip_many :struct_record_part { :skip_many ',' :skip_many :struct_record_part} [:skip_many,','] :skip_many '}'
:struct_record_part
               := :id :skip_many ':' :skip_many :ty_term_with_func
:upper_id      := [A-Z]{ [a-z] | [0-9] | '_' }
:def_func      := :id {:skip_many :id} :skip_many '=' :skip_many :expr
:id            := [a-z]{ [a-z] | [0-9] | '_' }
:expr          := :expr_app :skip_many { :op :skip_many :expr_app :skip_many }
:expr_app      := :term { :skip_many :term }
:named_params_constructor_call
               := :upper_id  :skip_many :named_params
:named_params  := '{' :skip_many :named_param { :skip_many ',' :skip_many :named_param } [:skip_many,','] :skip_many  '}'
:named_param   := :id :skip_many '=' :skip_many :expr
:infix         := ('infixr' | 'infixl') :skip_many1 :num :skip_many1 :op
:op            := '+' | '-' | '/' | '*' | '=='
:term          :=
                    (
                        :num |
                        :bool |
                        :if |
                        :named_params_constructor_call |
                        :id  |
                        :upper_id |
                        :paren |
                        :tuple |
                        :lambda
                    ){:skip_many '.' :skip_many (:id | :num) }
:paren         := '(' :skip_many :expr ')'
:num           := [0-9]+
:bool          := 'true' | 'false'
:if            := 'if' :skip_many :expr '{' :skip_many :expr '}' :skip_many 'else' :skip_many '{' :skip_many :expr '}'
:tuple         := '(' :skip_many [ :expr {',' :skip_many :expr} [',' :skip_many]] ')'
:lambda        := '\' :skip_many [ '[' :lambda_params ']' ] :lambda_params '->' :skip_many :expr
:lambda_params := :skip_many [ :id { :skip_many ',' :skip_many :id } :skip_many ]
:skip          := '\n' | :space | ' ' | '\t'
:comment       := '//' [^ \n ]*
:comments      := '/*' {:comments |[^(/*)(*/)]} '*/'
:skip_many     := {:skip}
:skip_many1    := :skip +
:ty_term       := 'Int32'| :id | :ty_paren | :ty_tuple | :upper_id
:ty_term_with_func
               := :ty_term | :ty_func
:ty_paren      := '(' :skip_many :ty_term_with_func :skip_many ')'
:ty_tuple      := '(' :skip_many [  :ty_term_with_func :skip_many {',' :skip_many :ty_term :skip_many} [',' :skip_many]] ')'
:ty_func       := :ty_term :skip_many '->' :skip_many  ( :ty_func | :ty_term )
:dec_func      := :id :skip_many '::' :skip_many :ty_func
:exturn_dec_func
                := 'ex' :skip_many :dec_func
```