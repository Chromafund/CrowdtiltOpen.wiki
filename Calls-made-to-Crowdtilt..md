Other than managing some keys and juggling the sandbox vs production environment, the Crowdtilt gem does very little. Listed below are the api calls to Crowdtilt's own payment system. To replace the backend, we need to reimplement each. It seems like a leaky abstraction to me to have `posts` and such http verbs, so I recommend we replace this leaky abstraction, like so: `Crowdtilt.updateCampaign(id, campaign)`

create a campaign
-----------------

-	`./app/controllers/admin/campaigns_controller.rb:33: response = Crowdtilt.post('/campaigns', {campaign: campaign})`
-	`./app/controllers/admin/campaigns_controller.rb:89: response = Crowdtilt.post('/campaigns', {campaign: campaign})`
-	`./app/controllers/admin/campaigns_controller.rb:242: response = Crowdtilt.post('/campaigns', {campaign: campaign})`

update a campaign
-----------------

-	`./app/controllers/admin/campaigns_controller.rb:245: response = Crowdtilt.put('/campaigns/' + @campaign.ct_campaign_id, {campaign: campaign})`

list payments, given a campaign
-------------------------------

-	`./app/controllers/admin/campaigns_controller.rb:264:# response = Crowdtilt.get('/campaigns/' + @campaign.ct_campaign_id + '/payments/' + params\[:payment_id])`
-	`./app/controllers/admin/campaigns_controller.rb:267:# response = Crowdtilt.get('/campaigns/' + @campaign.ct_campaign_id + '/payments?page=1&per_page=50')`
-	`./app/controllers/admin/campaigns_controller.rb:277:# response = Crowdtilt.get('/campaigns/' + @campaign.ct_campaign_id + "/payments?page=#{page}&per_page=50")`
-	`./lib/tasks/sync_payments.rake:14: response = Crowdtilt.get("campaigns/#{campaign.ct_campaign_id}/payments?page=1&per_page=100")`
-	`./lib/tasks/sync_payments.rake:26: response = Crowdtilt.get("campaigns/#{campaign.ct_campaign_id}/payments?page=#{x}&per_page=100")`

create a payment, given a campaign
----------------------------------

-	`./app/controllers/campaigns_controller.rb:149: response = Crowdtilt.post('/campaigns/' + @campaign.ct_campaign_id + '/payments', {payment: payment})`

refund a payment, given a campign
---------------------------------

-	`./app/models/payment.rb:69: Crowdtilt.post("/campaigns/#{self.campaign.ct_campaign_id}/payments/#{self.ct_payment_id}/refund")`

create a bank, given a user
---------------------------

-	`./app/controllers/admin_controller.rb:68: Crowdtilt.post('/users/' + @ct_admin_id + '/banks/default', {bank: bank})`

get a bank, given a user
------------------------

-	`./app/controllers/admin_controller.rb:84: response = Crowdtilt.get('/users/' + @ct_admin_id + '/banks/default')`
-	`./app/controllers/admin_controller.rb:99: response = Crowdtilt.get('/users/' + @ct_admin_id + '/banks/default')`

delete a bank, given a user
---------------------------

-	`./app/controllers/admin_controller.rb:104: Crowdtilt.delete('/users/' + @ct_admin_id + '/banks/' + response['bank']['id'])`

get a user
----------

-	`./app/controllers/admin_controller.rb:119: response = Crowdtilt.get('/users/' + @ct_admin_id)`

verify a user?
--------------

-	`./app/controllers/admin_controller.rb:132: response = Crowdtilt.post('/users/' + @ct_admin_id + '/verification', {verification: verification})`

update a user
-------------

-	`./app/controllers/application_controller.rb:54: sandbox_admin = Crowdtilt.post('/users', {user: sandbox_admin})`
-	`./app/models/settings.rb:47: production_admin = Crowdtilt.post('/users', {user: production_admin})`

make a user
-----------

-	`./app/controllers/campaigns_controller.rb:208: render text: Crowdtilt.create_user(email: params\[:email])['id']`

list users
----------

-	`./app/models/settings.rb:34: Crowdtilt.get('users')`
