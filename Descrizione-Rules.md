RuleTarget
  +company: String
  +name: String
  +member: String

RuleFunctionInstance
  +function: String
  +params: Array
  
Rule
  -targets : RuleTargetArray
  -name: String
  -id: int
  -ac_mode: int (0 per positivo, 1 per negativo)
  -ac_list: StringArray (stringhe di id amministratori abilitati/disabilitati in base a valore di ac_mode)
  -enabled: boolean
  -function: RuleFunctionInstance
  [setter e getter per tutti i campi, constructor con tutti campi tranne id]
  
RulesDAO (i metodi contattano il DB e restituiscono i dati)
  -DB: AWS::DynamoDB
  +add(rule: Rule) : boolean
  +getList(): RuleArray
  +remove(id: int): boolean
  +get(id: int): Rule
  +update(rule: Rule): boolean
  +RuleDAO() 

Function
  +function: String
  +id: int
  
FunctionsDAO (DAO per funzioni)
  +getList(): FunctionArray
  +add(fun: Function) : boolean
  +remove(id: int) : boolean
  +get(id: int) : boolean
  +update(fun: Function) : boolean
  

RulesService (modulo node.js per le lambda functions dell'endpoint /rules)
  -rules : RulesDAO
  -functions : FunctionsDAO
  +addRule(event: AddRuleEvent, context: LambdaContext, callback: function(data: Object))
  +deleteRule(event: DeleteRuleEvent, context: LambdaContext, callback: function(data: Object))
  +updateRule(event: UpdateRuleEvent, context: LambdaContext, callback: function(data: Object))
  +getRule(event: getRuleEvent, context LambdaContect, callback: function(data: RuleHttp))
  +getRuleList(event: AddRuleListEvent, context: LambdaContext, callback: function(data: RuleHttpArray))
  +getFunctionList(event: GetFunctionListEvent, context: LambdaContext, callback: function(data: FunctionArray))
  +getFunction(event: getFunctionEvent, context: LambdaContext, callback: function(data: Function))
  
RuleHttp
  come rule, solo senza metodi e con tutti i campi pubblici. constructor a partire da Rule?

