******SMP ******

****DESIGN****       

    * **Layer 0 : BUNCH**
                
                            Resposnibility :  Should maintain  social media  accounts and its  addresses
                             Inputs :  Name of Social media , user address ,password ,link  

                           ** API**
                                  A Bunch class that has the following methods 
                                 -   is_active : inputs  account name ,user name ,password,link
					           Return TRUE if the account is active else FALSE
			             
                                 -  pkt: inputs : account name , user name, password link 
					             Add the values into a dictinary Return Dictionary


* **Layer 1: Circular 	**	

                        Responsibility : maintain in circular 
                        inputs: message , names of accounts ,dictionary
			**API**
				- examiner: i/p dictionary , name of accounts for sent
                              o/p   list of accounts which are in dictionary 
                                                   and name of account for sent           
				- circular : i/p  message , name of accounts for sent
                                    o/p message,  dictionary  to send
		-Hidden: call examiner and create new dictionary using list from examiner and main dictionary 


* · Layer 2 : Proceed  

            Responsibility : send the messages in to given accounts	
       	   inputs: Message , accounts to send
            API
			- proceed    i/p message ,dictionary to send
                          o/p printed " send  Success " if send to all given accounts 
                              else return non send  accounts with reason  	
                            Hidden :
                                   take each values from the dictionary and try connect using its link  
                                   then send if applicable else apend that value to a new list 
                                                 

  
                             

