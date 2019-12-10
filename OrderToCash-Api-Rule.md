Serviço Order to Cash para inserir registros no oic_db

Ao receber uma requisição otc:
	
	Percorrer array de objeto recebido:

		Buscar na tabela order_to_cash pelo campo order_to_cash.minifactu_id <otc:header:minifactu_id>:

			Se encontrar:

				Se order_to_cash.erp_invoice_customer_status_transaction for diferente de ('error_trying_to_create_at_erp') 
				ou order_to_cash.erp_receivable_status_transaction for diferente de ('error_at_trying_to_process','error_trying_to_create_at_erp') 
				ou order_to_cash.erp_invoice_status_transaction for diferente de ('error_trying_to_create_at_erp')

					Retornar para o objeto da iteração:
			  					[...
				  					{
				  					  "minifactu_id": <minifactu_id>,
				  					  "type": "error",
				  					  "return_code": 6,
				  					  "message": "The order to cash transaction was already added to oic_db and is waiting to be process ! " 
				  					  "order_to_cash" : {
				  					  						"id" : order_to_cash.id,
				  					  						"created_at" : order_to_cash.created_at,
				  					  						"erp_invoice_customer_status_transaction" : order_to_cash.erp_invoice_customer_status_transaction,
				  					  						"erp_receivable_status_transaction" : order_to_cash.erp_receivable_status_transaction,
				  					  						"erp_invoice_status_transaction" : order_to_cash.erp_invoice_status_transaction,
				  					  						"erp_receipt_status_transaction" : order_to_cash.erp_receipt_status_transaction
				  					  					}			  					  
				  					}
			  					...]

			Se não encontrar:

			 	Buscar na tabela organization_from_to_version pelo campo organization_from_to_version.unity_identification <otc:header:unity_identification> (considerar o registro mais recente a partir do campo organization_from_to_version.created_at):

			 		Se não encontrar:

						Retornar para o item da iteração:
			  					[...
				  					{
				  					  "minifactu_id": <minifactu_id>,
				  					  "type": "error",
				  					  "return_code": 2,
				  					  "message": "The unity_identification sent " + <otc:header:unity_identification> + " doesn't  exist at oic_db. Please talk to ERP Team !" ,
				  					  "order_to_cash" : null
				  					}
			  					...]

			  		Se encontrar:

			  			Adicionar os valores dos campos organization_from_to_version.erp_business_unit, organization_from_to_version.erp_legal_entity, organization_from_to_version.erp_subsidiary, organization_from_to_version.acronym, organization_from_to_version.to_generate_customer, organization_from_to_version.to_generate_receivable, organization_from_to_version.to_generate_invoice no próprio objeto da iteração para utilizar posteriormente;

			  			Percorrer array de items do objeto da iteração:

			  				Se <otc:header:origin_system> for igual a 'smartsystem','racesystem' ou 'nossystem':

			  					Se os campos <otc:invoice:invoice_items:front_product_id> e <otc:invoice:invoice_items:front_plan_id> forem diferentes de nulo:

			  						Buscar na tabela product_from_to_version pelos campos product_from_to_version.country <header.country>, product_from_to_version.product_from_to_origin_system <header.origin_system>, product_from_to_version.product_from_to_operation <header.operation> e product_from_to_version.product_from_to_front_product_id <otc:invoice:invoice_items:front_product_id> (considerar o registro mais recente a partir do campo product_from_to_version.created_at):

			  							Se encontrar:

			  								Adicionar o valor do campo product_from_to_version.erp_item_ar_id no próprio item do objeto da iteração para utilizar posteriormente;

					  						Buscar na tabela plan_from_to_version pelos campos plan_from_to_version.country <header.country>, plan_from_to_version.plan_from_to_origin_system <header.origin_system>, plan_from_to_version.plan_from_to_operation <header.operation> e plan_from_to_version.plan_from_to_front_plan_id <otc:invoice:invoice_items:front_plan_id> (considerar o registro mais recente a partir do campo plan_from_to_version.created_at):

					  							Se encontrar:

													Adicionar o valor do campo plan_from_to_version.erp_gl_segment_id no próprio item do objeto da iteração para utilizar posteriormente;

												Se não encontrar:

													Retornar para o item da iteração:
										  					[...
											  					{
											  					  "minifactu_id": <minifactu_id>,
											  					  "type": "error",
											  					  "return_code": 4,
											  					  "message": "The front_plan_id <otc:invoice:invoice_items:front_plan_id> sent doesn't exist at oic_db. Please talk to ERP Team !" ,
											  					  "order_to_cash" : null
											  					}
										  					...]	

			  							Se não encontrar

											Retornar para o item da iteração:
								  					[...
									  					{
									  					  "minifactu_id": <minifactu_id>,
									  					  "type": "error",
									  					  "return_code": 3,
									  					  "message": "The front_product_id <otc:invoice:invoice_items:front_product_id> sent doesn't exist at oic_db. Please talk to ERP Team !" ,
									  					  "order_to_cash" : null
									  					}
								  					...]

								Se <otc:invoice:invoice_items:front_addon_id> for igual for diferente de nulo:

			  						Buscar na tabela addon_from_to_version pelos campos addon_from_to_version.country <header.country>, addon_from_to_version.addon_from_to_origin_system <header.origin_system>, addon_from_to_version.addon_from_to_operation <header.operation> e addon_from_to_version.addon_from_to_front_addon_id <otc:invoice:invoice_items:front_addon_id> (considerar o registro mais recente a partir do campo addon_from_to_version.created_at):

			  							Se encontrar:

			  								Adicionar o valor do campo addon_from_to_version.erp_gl_segment_id e addon_from_to_version.erp_gl_segment_id no próprio item do objeto da iteração para utilizar posteriormente;

			  							Se não encontrar:

											Retornar para o item da iteração:
								  					[...
									  					{
									  					  "minifactu_id": <minifactu_id>,
									  					  "type": "error",
									  					  "return_code": 5,
									  					  "message": "The front_addon_id <otc:invoice:invoice_items:front_addon_id> sent doesn't exist at oic_db. Please talk to ERP Team !" ,
									  					  "order_to_cash" : null
									  					}
								  					...]	

								Se não:

									Retornar para o item da iteração:
						  					[...
							  					{
							  					  "minifactu_id": <minifactu_id>,
							  					  "type": "error",
							  					  "return_code": 6,
							  					  "message": "Order to cash transactions from <header.origin_system> must have front_product_id and front_plan_id simultaneously or only front_addon_id filled at invoice_items" ,
							  					  "order_to_cash" : null
							  					}
						  					...]									

						  	Se <otc:header:origin_system> for igual a 'biosystem':

						  		Se o campo <otc:invoice:invoice_items:front_product_id> for diferente de nulo:

			  						Buscar na tabela product_from_to_version pelos campos product_from_to_version.country <header.country>, product_from_to_version.product_from_to_origin_system <header.origin_system>, product_from_to_version.product_from_to_operation <header.operation> e product_from_to_version.product_from_to_front_product_id <otc:invoice:invoice_items:front_product_id> (considerar o registro mais recente a partir do campo product_from_to_version.created_at):

			  							Se encontrar:

			  								Adicionar o valor do campo product_from_to_version.erp_gl_segment_id e product_from_to_version.erp_gl_segment_id no próprio item do objeto da iteração para utilizar posteriormente;


			  							Se não encontrar

											Retornar para o item da iteração:
								  					[...
									  					{
									  					  "minifactu_id": <minifactu_id>,
									  					  "type": "error",
									  					  "return_code": 3,
									  					  "message": "The front_product_id <otc:invoice:invoice_items:front_product_id> sent doesn't exist at oic_db. Please talk to ERP Team !" ,
									  					  "order_to_cash" : null
									  					}
								  					...]

								Se o campo <otc:invoice:invoice_items:front_plan_id> for diferente de nulo:


			  						Buscar na tabela plan_from_to_version pelos campos plan_from_to_version.country <header.country>, plan_from_to_version.product_from_to_origin_system <header.origin_system>, plan_from_to_version.product_from_to_operation <header.operation> e plan_from_to_version.product_from_to_front_product_id <otc:invoice:invoice_items:plan_product_id> (considerar o registro mais recente a partir do campo plan_from_to_version.created_at):

			  							Se encontrar:

			  								Adicionar o valor do campo plan_from_to_version.erp_gl_segment_id e plan_from_to_version.erp_gl_segment_id no próprio item do objeto da iteração para utilizar posteriormente;

			  							Se não encontrar

											Retornar para o item da iteração:
								  					[...
									  					{
									  					  "minifactu_id": <minifactu_id>,
									  					  "type": "error",
									  					  "return_code": 5,
									  					  "message": "The front_addon_id <otc:invoice:invoice_items:front_addon_id> sent doesn't exist at oic_db. Please talk to ERP Team !" ,
									  					  "order_to_cash" : null
									  					}
								  					...]	

								Se não:

									Retornar para o item da iteração:
						  					[...
							  					{
							  					  "minifactu_id": <minifactu_id>,
							  					  "type": "error",
							  					  "return_code": 7,
							  					  "message": "Order to cash transactions from <header.origin_system> must have front_product_id or front_plan_id filled at invoice_items" ,
							  					  "order_to_cash" : null
							  					}
						  					...]

						  	Se não (ou seja, se for qualquer origin_system diferente das anteriores):

						  		Se o campo <otc:invoice:invoice_items:front_product_id> for diferente de nulo:

			  						Buscar na tabela product_from_to_version pelos campos product_from_to_version.country <header.country>, product_from_to_version.product_from_to_origin_system <header.origin_system>, product_from_to_version.product_from_to_operation <header.operation> e product_from_to_version.product_from_to_front_product_id <otc:invoice:invoice_items:front_product_id> (considerar o registro mais recente a partir do campo product_from_to_version.created_at):

			  							Se encontrar:

			  								Adicionar o valor do campo product_from_to_version.erp_gl_segment_id e product_from_to_version.erp_gl_segment_id no próprio item do objeto da iteração para utilizar posteriormente;


			  							Se não encontrar

											Retornar para o item da iteração:
								  					[...
									  					{
									  					  "minifactu_id": <minifactu_id>,
									  					  "type": "error",
									  					  "return_code": 3,
									  					  "message": "The front_product_id <otc:invoice:invoice_items:front_product_id> sent doesn't exist at oic_db. Please talk to ERP Team !" ,
									  					  "order_to_cash" : null
									  					}
								  					...]
								Se não:

									Retornar para o item da iteração:
						  					[...
							  					{
							  					  "minifactu_id": <minifactu_id>,
							  					  "type": "error",
							  					  "return_code": 8,
							  					  "message": "Order to cash transactions from <header.origin_system> must have front_product_id filled at invoice_items" ,
							  					  "order_to_cash" : null
							  					}
						  					...]

		Se passar por todas as validações anteriores:

			Inserir <otc:header> na order_to_cash e recuperar order_to_cash.id, order_to_cash.created_at, order_to_cash.erp_invoice_customer_status_transaction, order_to_cash.erp_receivable_status_transaction, order_to_cash.erp_invoice_status_transaction e order_to_cash.erp_receipt_status_transaction do registro que acabou de ser incluído

				Adicionar o valor order_to_cash.id no próprio objeto <otc:invoice_customer>

				Inserir <otc:invoice_customer> na tabela invoice_customer

				Adicionar o valor order_to_cash.id no próprio objeto <otc:receivable>

				Inserir <otc:invoice_customer> na tabela receivable

				Adicionar o valor order_to_cash.id no próprio objeto <otc:invoice>

				Inserir <otc:invoice> na tabela invoice (considerar somente os campos order_to_cash_id, transaction_type e is_overdue_recovery);

				Adicionar o valor invoice.id em todos os items do próprio objeto <otc:invoice:invoice_items>

				Inserir <otc:invoice:invoice_items> na tabela invoice_items

				Retornar para o objeto da iteração:
		  					[...
			  					{
			  					  "minifactu_id": <minifactu_id>,
			  					  "type": "success",
			  					  "return_code": 1,
			  					  "message": "The order to cash transaction was added to oic_db successfully !" 
			  					  "order_to_cash" : {
			  					  						"id" : order_to_cash.id,
			  					  						"created_at" : order_to_cash.created_at,
			  					  						"erp_invoice_customer_status_transaction" : order_to_cash.erp_invoice_customer_status_transaction,
			  					  						"erp_receivable_status_transaction" : order_to_cash.erp_receivable_status_transaction,
			  					  						"erp_invoice_status_transaction" : order_to_cash.erp_invoice_status_transaction,
			  					  						"erp_receipt_status_transaction" : order_to_cash.erp_receipt_status_transaction
			  					  					}			  					  
			  					}
		  					...]				