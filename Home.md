Welcome to the SMP wiki!
SMP stands for Social Media Messaging Process which used for posting a message in to selected accounts in different platforms


****Design****


****Layer 0 : Bunch  ****
            Resposibility :  Should maintain  social media  accounts and its  adresses
            Inputs :  Name of Social media , user address ,password ,link    
            **API**
                   A Bunch class that has the following metods 
                        -   is_active : inputs  account name ,user name ,password,link
		      		        Return TRUE if the account is active else FALSE
			-  pkt: inputs : account name , user name, password link 
					 Add the values into a dictionary Return Dictionary


****Layer 1: Circular ****		
            Responsibility : maintanin circular 
            inputs: message , names of accounts ,dictionory
            **API**
			- examinar: i/p dictionary , name of accounts for sent 	
			            o/p   list of accounts which are in dictionary and name of account for send
			- circular : i/p  message , name of accounts for sent
                                     o/p message,  dictionary  to send
			Hidden: call examiner and create new dictionory using list from examinar and main dictionary


****Layer 2 :Proceed**** 
                     Resposibility : send the messages in to given accounts			
                     inputs: Message , accounts to send 						
             **API**
		- proceed    i/p message dictionary to send
                             o/p print" send  Success " if send to all given accounts 
                                 else return unsended accounts with reason 
                  Hidden :
                     take each values from the dictionory and try connect using its link then send if aplicable 
                     else add that value to a new list 
                                                 
