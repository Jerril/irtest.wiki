* Signup: 
    * API: POST {base_url}/user
    * Payload: email
    * Action:
        * This sends a link to the email provided - This links contains a token
        * Clicking on the link takes you to the account setup page (frontend need to provide URL for that)
* Signup/Email Token Verification
    * API: PUT {base_url}/user/verify-signup-token
    * Payload: token
    * Action:
        * This verifies the email provided in the step above
        * If the token in the URL is invalid; Display an invalid-token page
        * If the token is valid; Display the next onboarding flow where they enter their business and personal information
* Setup Account
    * API: POST {base_url}/user/setup
    * Payload:  check documentation
    * Action:
        * Collects your business & personal information
        * Once all the fields are filled and submitted; an account is created. You can then login afterwards
* Login
    * API: POST {base_url}/login
    * Payload:  email, password
    * Action:
        * For a new user on first login; You are logged in once the credentials is verified to be correct
        * For subsequent logins; You’re asked to enter an MFA token from google auth after your credential has been confirmed to be correct
        * On how to verify MFA check the verifying MFA in the sections below
* Verify Login MFA
    * API: POST {base_url}/login/verify-mfa
    * Payload:  email, googleOtp
    * Action:
        * This is the final step for users that have MFA enabled. It comes after the step above
        * If the googleOtp provided is correct, an access-token will be issued. User then has access to the platform afterwards
* Setting up MFA (Initiate)
    * API: PUT {base_url}/user/mfa/setup
    * Payload:  You need to be authenticated
    * Action:
        * This generates a base32 QRCode image and secret-code which the users will scan/input into the google auth app
        * The next step is to verify MFA setup below
* Verify MFA Setup
    * API: PUT {base_url}/user/mfa/verify
    * Payload:  googleOtp
    * Action:
        * After user scans QRCode or enters secret key; the are the asked to input the token on the google auth app to complete mfa setup
        * If the code is correct; MFA setup with google auth is successful and the endpoint sends a success message
* Forgot Password (Initiate)
    * API: POST {base_url}/auth/forgot-password
    * Payload:  email
    * Action:
        * This checks if the email exists on the system; and send a reset password link to email if it does
* Forgot Password Token Verification
    * API: PUT {base_url}/auth/validate-fp-token
    * Payload:  token
    * Action:
        * This verifies the email provided in the step above - check lf it exists on the system
        * If the token in the URL is invalid; Display an invalid-token page
        * If the token is valid; Go to the next step to reset password and verify google auth OTP entered by user
* Complete Forgot Password & MFA Verification
    * API: PUT {base_url}/auth/reset-password
    * Payload:  email, newPassword, googleOtp
    * Action:
        * The new password form is displayed, after user enters the password & click submit, they should get a textbox to  input their google auth OTP & submit
        * Once the OTP is verified to the correct, their password is updated and they can login with the new password
