Welcome to the Data_cleaning-in-R wiki!
 
  In the chapter 2: we deals with A.Member ship constraits which means if we have column like marraige status then we have only two options 'married','un-married',more than this there are no more values right.In same manner if we have T-shirt size columns we have values like 's','m','L','xL' like that but not 's/m' yes or no. due to technical or type errors this may occur so  in this case we simply check with we take table_A with all different columns and table_B with only specify members of factors like 's','m','L','XL' in this table then we use 
                                  
                                    Fashion_design %>%
                                  semi_join(T-shirt_sizes, by = "sizes")

                                  B.Categorical values like 'unique' ' unique',' unique ','unique ' which are all same but due to different white spaces in values makes different catogerical values so in this case we need to merge all into one categorical value by   
                                    str_trim(column)   which removes all white spaces in values.
                                    str_to_lower()      which converts all values to lower case.
                                    str_to_upper()      which coverts all values into upper case.

here if any categorical values are just one but more kinds then we all make those into a single category like 

                                  other_categories=c("amphibian","fish","bug","invertebrate","reptile")
                                   animals %>%
                                   mutate(type_collapsed = fct_collapse(type_trimmed, other = other_categories))

'                                C. Unifying formats this will me in case where we generally see the phone number columns which some are with (+91) 95687452**,and some are 95687452** which are same but inconsistency occured so we gonna use                       
                                  str_detect(column,fixed("(")) -->to find which columns having left paranthesis
                                  str_replace_all(columns,fixed("("),' ') -->which replace left paranthesis with empty space 
                                  str_remove_all('-') -->removes any values contains hyphens in columns.
                                  str_length(column)  -->to find length of values in column.