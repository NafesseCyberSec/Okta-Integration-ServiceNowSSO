# Okta-Integration-ServiceNowSSO
Step by Step Lab documentation setting up Okta using SSO on your ServiceNow instance

Goal
•	Configure Okta as the Identity Provider (IdP)
•	Configure ServiceNow as the Service Provider (SP) using SAML 2.0


Step 1: Prepare ServiceNow

•	Log in to ServiceNow as admin
•	Navigate to System Definition → Plugins
•	Activate Multi-Provider SSO plugin


Step 2: Create SAML Application in Okta
•	Log in to Okta Admin Console
•	Go to Applications → Applications
•	Create App Integration → SAML 2.0
•	Name app (ServiceNow SSO)


Step 3: Configure SAML Settings in Okta
•	Leave SSO URL and Audience URI blank initially
•	Set NameID format to Email or Username
•	Add attributes: email, first_name, last_name


Step 4: Download Okta IdP Metadata
•	Go to Sign On tab
•	View SAML setup instructions
•	Download IdP metadata XML


Step 5: Configure ServiceNow Identity Provider
•	Navigate to Multi-Provider SSO → Identity Providers
•	Create new SAML provider
•	Import Okta IdP metadata


Step 6: Configure ServiceNow SAML Settings
•	Set User Field to email or username
•	Confirm ACS URL
•	Save configuration


Step 7: Update Okta with ServiceNow SP Values
•	Edit Okta SAML app
•	Add ACS URL and Entity ID from ServiceNow


Step 8: Assign Users in Okta
•	Assign users or groups to app


Step 9: Test SSO
•	Launch ServiceNow app from Okta dashboard
•	Verify passwordless login

