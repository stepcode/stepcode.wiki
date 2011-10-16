## File Released_P20is.exp
### Schema ISO13584_GENERIC_EXPRESSIONS_SCHEMA
<a name="fedex_plus_o">
### Standard Output
</a><pre>
Creating /opt/step/test-scl/build_plib/ISO13584_GENERIC_EXPRESSIONS_SCHEMA for schema ISO13584_GENERIC_EXPRESSIONS_SCHEMA
Running fedex_plus for ISO13584_GENERIC_EXPRESSIONS_SCHEMA...
Resolution successful.  Writing C++ output...

MULTIPLE INHERITANCE for entity: binary_numeric_expression
	SUPERTYPE 1: numeric_expression (principal supertype)
	SUPERTYPE 2: binary_generic_expression

MULTIPLE INHERITANCE for entity: unary_numeric_expression
	SUPERTYPE 1: numeric_expression (principal supertype)
	SUPERTYPE 2: unary_generic_expression

MULTIPLE INHERITANCE for entity: simple_boolean_expression
	SUPERTYPE 1: boolean_expression (principal supertype)
	SUPERTYPE 2: simple_generic_expression

MULTIPLE INHERITANCE for entity: boolean_literal
	SUPERTYPE 1: simple_boolean_expression (principal supertype)
	SUPERTYPE 2: generic_literal

MULTIPLE INHERITANCE for entity: simple_numeric_expression
	SUPERTYPE 1: numeric_expression (principal supertype)
	SUPERTYPE 2: simple_generic_expression

MULTIPLE INHERITANCE for entity: literal_number
	SUPERTYPE 1: simple_numeric_expression (principal supertype)
	SUPERTYPE 2: generic_literal

MULTIPLE INHERITANCE for entity: unary_boolean_expression
	SUPERTYPE 1: boolean_expression (principal supertype)
	SUPERTYPE 2: unary_generic_expression

MULTIPLE INHERITANCE for entity: value_function
	SUPERTYPE 1: numeric_expression (principal supertype)
	SUPERTYPE 2: unary_generic_expression

MULTIPLE INHERITANCE for entity: interval_expression
	SUPERTYPE 1: boolean_expression (principal supertype)
	SUPERTYPE 2: multiple_arity_generic_expression

MULTIPLE INHERITANCE for entity: concat_expression
	SUPERTYPE 1: string_expression (principal supertype)
	SUPERTYPE 2: multiple_arity_generic_expression

MULTIPLE INHERITANCE for entity: numeric_defined_function
	SUPERTYPE 1: numeric_expression (principal supertype)
	SUPERTYPE 2: defined_function

MULTIPLE INHERITANCE for entity: comparison_expression
	SUPERTYPE 1: boolean_expression (principal supertype)
	SUPERTYPE 2: binary_generic_expression

MULTIPLE INHERITANCE for entity: multiple_arity_numeric_expression
	SUPERTYPE 1: numeric_expression (principal supertype)
	SUPERTYPE 2: multiple_arity_generic_expression

MULTIPLE INHERITANCE for entity: numeric_variable
	SUPERTYPE 1: simple_numeric_expression (principal supertype)
	SUPERTYPE 2: variable

MULTIPLE INHERITANCE for entity: length_function
	SUPERTYPE 1: numeric_expression (principal supertype)
	SUPERTYPE 2: unary_generic_expression

MULTIPLE INHERITANCE for entity: multiple_arity_boolean_expression
	SUPERTYPE 1: boolean_expression (principal supertype)
	SUPERTYPE 2: multiple_arity_generic_expression

MULTIPLE INHERITANCE for entity: index_expression
	SUPERTYPE 1: string_expression (principal supertype)
	SUPERTYPE 2: binary_generic_expression

MULTIPLE INHERITANCE for entity: boolean_variable
	SUPERTYPE 1: simple_boolean_expression (principal supertype)
	SUPERTYPE 2: variable

MULTIPLE INHERITANCE for entity: boolean_defined_function
	SUPERTYPE 1: defined_function (principal supertype)
	SUPERTYPE 2: boolean_expression

MULTIPLE INHERITANCE for entity: binary_boolean_expression
	SUPERTYPE 1: boolean_expression (principal supertype)
	SUPERTYPE 2: binary_generic_expression

MULTIPLE INHERITANCE for entity: format_function
	SUPERTYPE 1: string_expression (principal supertype)
	SUPERTYPE 2: binary_generic_expression

MULTIPLE INHERITANCE for entity: substring_expression
	SUPERTYPE 1: string_expression (principal supertype)
	SUPERTYPE 2: multiple_arity_generic_expression

MULTIPLE INHERITANCE for entity: string_defined_function
	SUPERTYPE 1: defined_function (principal supertype)
	SUPERTYPE 2: string_expression

MULTIPLE INHERITANCE for entity: simple_string_expression
	SUPERTYPE 1: string_expression (principal supertype)
	SUPERTYPE 2: simple_generic_expression

MULTIPLE INHERITANCE for entity: string_literal
	SUPERTYPE 1: simple_string_expression (principal supertype)
	SUPERTYPE 2: generic_literal

MULTIPLE INHERITANCE for entity: string_variable
	SUPERTYPE 1: simple_string_expression (principal supertype)
	SUPERTYPE 2: variable
Finished writing files.
</pre>
<a name="lib_e"></a><a name="lib_w"></a>
### stderr from compiling lib
<pre>
/opt/step/test-scl/build_plib/ISO13584_GENERIC_EXPRESSIONS_SCHEMA/compstructs.cc: In function ‘ComplexCollect* gencomplex()’:
/opt/step/test-scl/build_plib/ISO13584_GENERIC_EXPRESSIONS_SCHEMA/compstructs.cc:23:41: warning: unused variable ‘next14’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_GENERIC_EXPRESSIONS_SCHEMA/compstructs.cc:23:50: warning: unused variable ‘next15’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_GENERIC_EXPRESSIONS_SCHEMA/compstructs.cc:24:14: warning: unused variable ‘next16’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_GENERIC_EXPRESSIONS_SCHEMA/compstructs.cc:24:23: warning: unused variable ‘next17’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_GENERIC_EXPRESSIONS_SCHEMA/compstructs.cc:24:32: warning: unused variable ‘next18’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_GENERIC_EXPRESSIONS_SCHEMA/compstructs.cc:24:41: warning: unused variable ‘next19’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_GENERIC_EXPRESSIONS_SCHEMA/compstructs.cc:24:50: warning: unused variable ‘next20’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_GENERIC_EXPRESSIONS_SCHEMA/compstructs.cc:25:14: warning: unused variable ‘next21’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_GENERIC_EXPRESSIONS_SCHEMA/compstructs.cc:25:23: warning: unused variable ‘next22’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_GENERIC_EXPRESSIONS_SCHEMA/compstructs.cc:25:32: warning: unused variable ‘next23’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_GENERIC_EXPRESSIONS_SCHEMA/compstructs.cc:25:41: warning: unused variable ‘next24’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_GENERIC_EXPRESSIONS_SCHEMA/compstructs.cc:25:50: warning: unused variable ‘next25’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_GENERIC_EXPRESSIONS_SCHEMA/compstructs.cc:26:14: warning: unused variable ‘next26’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_GENERIC_EXPRESSIONS_SCHEMA/compstructs.cc:26:23: warning: unused variable ‘next27’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_GENERIC_EXPRESSIONS_SCHEMA/compstructs.cc:26:32: warning: unused variable ‘next28’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_GENERIC_EXPRESSIONS_SCHEMA/compstructs.cc:26:41: warning: unused variable ‘next29’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_GENERIC_EXPRESSIONS_SCHEMA/compstructs.cc:26:50: warning: unused variable ‘next30’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_GENERIC_EXPRESSIONS_SCHEMA/SdaiAll.cc: In function ‘void InitSchemasAndEnts(Registry&)’:
/opt/step/test-scl/build_plib/ISO13584_GENERIC_EXPRESSIONS_SCHEMA/SdaiAll.cc:13:19: warning: unused variable ‘ui’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_GENERIC_EXPRESSIONS_SCHEMA/SdaiAll.cc:15:25: warning: unused variable ‘ur’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_GENERIC_EXPRESSIONS_SCHEMA/SdaiAll.cc:17:21: warning: unused variable ‘gr’ [-Wunused-variable]
/opt/step/test-scl/build_plib/ISO13584_GENERIC_EXPRESSIONS_SCHEMA/SdaiISO13584_GENERIC_EXPRESSIONS_SCHEMA.cc:17:12: warning: ‘debug_access_hooks’ defined but not used [-Wunused-variable]
</pre>
<a name="p21read_e"></a><a name="p21read_w"></a>
### stderr from compiling p21read
<pre>
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_concat_expression'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiSquare_root_function::SdaiSquare_root_function()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiOdd_function::SdaiOdd_function()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiCos_function::SdaiCos_function()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiMod_expression::SdaiMod_expression()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiUnary_function_call::SdaiUnary_function_call()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_simple_string_expression'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_interval_expression'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiAbs_function::SdaiAbs_function()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_int_literal'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiMultiple_arity_boolean_expression::SdaiMultiple_arity_boolean_expression()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiTan_function::SdaiTan_function()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_square_root_function'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiBinary_numeric_expression::SdaiBinary_numeric_expression()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiExp_function::SdaiExp_function()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_value_function'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_minimum_function'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_comparison_less'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_odd_function'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_multiple_arity_boolean_expression'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_length_function'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiMinimum_function::SdaiMinimum_function()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_comparison_greater_equal'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiString_expression::SdaiString_expression()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiInt_value_function::SdaiInt_value_function()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_minus_function'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_mult_expression'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiModel_contents_iso13584_expressions_schema::SdaiModel_contents_iso13584_expressions_schema()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_numeric_defined_function'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_asin_function'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiSlash_expression::SdaiSlash_expression()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiMinus_function::SdaiMinus_function()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiAnd_expression::SdaiAnd_expression()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_or_expression'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_simple_numeric_expression'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_comparison_expression'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_slash_expression'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiFormat_function::SdaiFormat_function()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_multiple_arity_numeric_expression'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_boolean_expression'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiInt_numeric_variable::SdaiInt_numeric_variable()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_int_numeric_variable'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiSimple_numeric_expression::SdaiSimple_numeric_expression()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiInt_literal::SdaiInt_literal()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiIndex_expression::SdaiIndex_expression()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiReal_defined_function::SdaiReal_defined_function()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_real_literal'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiComparison_expression::SdaiComparison_expression()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_int_value_function'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiBoolean_variable::SdaiBoolean_variable()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_unary_numeric_expression'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_literal_number'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_power_expression'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiDiv_expression::SdaiDiv_expression()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_string_literal'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiReal_literal::SdaiReal_literal()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_and_expression'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_binary_boolean_expression'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiBoolean_literal::SdaiBoolean_literal()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiVariable::SdaiVariable()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'create_SdaiModel_contents_iso13584_expressions_schema()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_abs_function'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiSin_function::SdaiSin_function()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiOr_expression::SdaiOr_expression()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_defined_function'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_maximum_function'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 's_iso13584_expressions_schema'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_atan_function'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiPlus_expression::SdaiPlus_expression()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiUnary_boolean_expression::SdaiUnary_boolean_expression()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_exp_function'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiMult_expression::SdaiMult_expression()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_log10_function'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiInteger_defined_function::SdaiInteger_defined_function()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_mod_expression'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiLength_function::SdaiLength_function()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_real_defined_function'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiNumeric_defined_function::SdaiNumeric_defined_function()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiSimple_string_expression::SdaiSimple_string_expression()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_binary_function_call'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_numeric_expression'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiBinary_function_call::SdaiBinary_function_call()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_simple_boolean_expression'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiComparison_less::SdaiComparison_less()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiComparison_greater_equal::SdaiComparison_greater_equal()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_equals_expression'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiSimple_boolean_expression::SdaiSimple_boolean_expression()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_acos_function'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_xor_expression'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiValue_function::SdaiValue_function()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_unary_function_call'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiReal_numeric_variable::SdaiReal_numeric_variable()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiAsin_function::SdaiAsin_function()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiEquals_expression::SdaiEquals_expression()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiPower_expression::SdaiPower_expression()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiMaximum_function::SdaiMaximum_function()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiBinary_boolean_expression::SdaiBinary_boolean_expression()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_format_function'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_real_numeric_variable'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_expression'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiSubstring_expression::SdaiSubstring_expression()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_minus_expression'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_sql_mappable_defined_function'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiMinus_expression::SdaiMinus_expression()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiISO13584_EXPRESSIONS_SCHEMAInit(Registry&)'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_integer_defined_function'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiMultiple_arity_numeric_expression::SdaiMultiple_arity_numeric_expression()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiComparison_greater::SdaiComparison_greater()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiLiteral_number::SdaiLiteral_number()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiExpression::SdaiExpression()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_binary_numeric_expression'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_div_expression'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiComparison_less_equal::SdaiComparison_less_equal()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_comparison_not_equal'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiLog_function::SdaiLog_function()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiAtan_function::SdaiAtan_function()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_tan_function'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiString_variable::SdaiString_variable()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_boolean_literal'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiString_literal::SdaiString_literal()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_string_variable'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_plus_expression'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_index_expression'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_cos_function'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiXor_expression::SdaiXor_expression()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiNumeric_variable::SdaiNumeric_variable()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_comparison_greater'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_not_expression'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_numeric_variable'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiDefined_function::SdaiDefined_function()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_multiple_arity_function_call'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiLog10_function::SdaiLog10_function()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_comparison_less_equal'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiLike_expression::SdaiLike_expression()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_unary_boolean_expression'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiNot_expression::SdaiNot_expression()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_log2_function'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_substring_expression'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiNumeric_expression::SdaiNumeric_expression()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_like_expression'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiBoolean_expression::SdaiBoolean_expression()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_variable'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_boolean_defined_function'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_string_expression'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiConcat_expression::SdaiConcat_expression()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_log_function'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_string_defined_function'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiMultiple_arity_function_call::SdaiMultiple_arity_function_call()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiLog2_function::SdaiLog2_function()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiUnary_numeric_expression::SdaiUnary_numeric_expression()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiComparison_equal::SdaiComparison_equal()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiString_defined_function::SdaiString_defined_function()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiSql_mappable_defined_function::SdaiSql_mappable_defined_function()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_sin_function'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiInterval_expression::SdaiInterval_expression()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiAcos_function::SdaiAcos_function()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_comparison_equal'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiBoolean_defined_function::SdaiBoolean_defined_function()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'SdaiComparison_not_equal::SdaiComparison_not_equal()'
../lib/libsdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.so: undefined reference to 'iso13584_expressions_schemae_boolean_variable'
collect2: ld returned 1 exit status
make[3]: *** [bin/p21read_sdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA] Error 1
make[2]: *** [data/CMakeFiles/p21read_sdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.dir/all] Error 2
make[1]: *** [data/CMakeFiles/p21read_sdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA.dir/rule] Error 2
make: *** [p21read_sdai_ISO13584_GENERIC_EXPRESSIONS_SCHEMA] Error 2
</pre>
### end
