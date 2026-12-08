# Spencer Hill and Denise Braithwaite

## Self Attacks

### Spencer

1.  Date: December 4, 2026 \
    Target: pizza.spencerhill.click \
    Classification: Identification and Authentication Failures \
    Severity: 2 \
    Description: Authentication bypass using empty password \
    Images: \
    <img src="../penetrationTestsImages/selfAttack1_Spencer.png"> \
    Corrections: Verify password on the backend, including checking to make sure the length isn't zero.

2.  Date: December 4, 2026 \
    Target: pizza.spencerhill.click \
    Classification: Security Misconfiguration \
    Severity: 3 \
    Description: Authentication using publicly documented default administrator credentials \
    Images: \
    <img src="../penetrationTestsImages/selfAttack2_Spencer.png" width="65%"> \
    Corrections: Remove or change all default accounts and passwords.

3.  Date: December 4, 2026 \
    Target: pizza.spencerhill.click \
    Classification: Broken Access Control \
    Severity: 3 \
    Description: Authenticated user with diner privileges was able to delete a franchise through API despite lacking administrative authorization. \
    Images: \
    <img src="../penetrationTestsImages/selfAttack3_Spencer.png"> \
    Corrections: Enforce authorization checks on all franchise management endpoints.

4.  Date: December 4, 2026 \
    Target: pizza.spencerhill.click \
    Classification: Insecure Design \
    Severity: 2 \
    Description: Purchased pizza for negative total price by modifying the order data submitted to the API \
    Images: \
    <img src="../penetrationTestsImages/selfAttack4_Spencer.png"> \
    Corrections: Move prices to the backend to prevent price tampering.

5.  Date: December 4, 2026 \
    Target: pizza.spencerhill.click \
    Classification: Mishandled Exceptions \
    Severity: 1 \
    Description: The application returned raw MySQL error information to the client \
    Images: \
    <img src="../penetrationTestsImages/selfAttack5_Spencer.png" width="50%"> \
    Corrections: Convert to parameterized statements / return generic error messages rather than raw database exceptions

### Denise

1.  Date: December 2, 2026 \
    Target: pizza.puroguramu.click \
    Classification: Insecure Design \
    Severity: 2 - Medium \
    Description: Price of pizza was edited to be negative, taking bitcoin from the store \
    Images: \
    <img src="../penetrationTestsImages/success_price_change_Denise.png" width="50%"> \
    Corrections: Prices of pizzas are now referenced from the database, not sent by the user in an order request.

2.  Date: December 3, 2026 \
    Target: pizza.puroguramu.click \
    Classification: Injection \
    Severity: 1 - Low \
    Description: Admin email was changed via SQL injection, so admin can no longer access the account. \
    Images: \
    <img src="../penetrationTestsImages/SQL_success_1_Denise.png" width="50%"> <img src="../penetrationTestsImages/SQL_success_2_Denise.png" width="50%"> \
    Corrections: Changed database user update functionality to sanitize user inputs before creating the update query.

3.  Date: December 3, 2026 \
    Target: pizza.puroguramu.click \
    Classification: Identification and Authentication Failures \
    Severity: 3 - High \
    Description: Brute force revealed a weak admin password and gave full admin functionality to the attacker. \
    Images: \
    <img src="../penetrationTestsImages/admin_success_Denise.png" width="50%"> \
    Corrections: Changed the admin password to a long passphrase.

4.  Date: December 3, 2026 \
    Target: pizza.puroguramu.click \
    Classification: Identification and Authentication Failures \
    Severity: 2 - Medium \
    Description: Brute force revealed weak franchisee password and gave full franchisee functionality for the ‘pizza franchise’ to the attacker. \
    Images: \
    <img src="../penetrationTestsImages/franchisee_success_Denise.png" width="50%"> \
    Corrections: Changed the existing franchisee password to a long passphrase.

5.  Date: December 3, 2026 \
    Target: pizza.puroguramu.click \
    Classification: Broken Access Control \
    Severity: 3 - High \
    Description: Allowed an unauthenticated, non-admin and non-franchisee user to delete franchises. \
    Images: \
    <img src="../penetrationTestsImages/delete_success_1.png" width="50%"> <img src="../penetrationTestsImages/delete_success_2.png" width="50%"> <img src="../penetrationTestsImages/delete_success_3.png" width="50%"> \
    Corrections: Added authentication and role requirements to franchise deletion.

## Peer Attacks

### Spencer

1.  Date: December 7, 2026 \
    Target: https://pizza.puroguramu.click/ \
    Classification: Mishandled Exception \
    Severity: 0 \
    Description: Attempted to get an error message by malforming SQL query to get system information such as the type of database. \
    Images: \
    <img src="../penetrationTestsImages/peerAttack1_Spencer.png" width="50%"> \
    Corrections: Attack failed; no corrections needed.

2.  Date: December 7, 2026 \
    Target: https://pizza.puroguramu.click/ \
    Classification: Security Misconfiguration \
    Severity: 0 \
    Description: Attempted to login using the default admin credentials. \
    Images: \
    <img src="../penetrationTestsImages/peerAttack2_Spencer.png"> \
    Corrections: Attack failed; no corrections needed.

3.  Date: December 7, 2026
    Target: https://pizza.puroguramu.click/ \
    Classification: Identification and Authentication Failures \
    Severity: 0 \
    Description: Attempted to login with an empty password using a curl command. \
    Images: \
    <img src="../penetrationTestsImages/peerAttack3_Spencer.png"> \
    Corrections: Attack failed; no corrections needed.

4.  Date: December 7, 2026
    Target: https://pizza.puroguramu.click/ \
    Classification: Broken Access Control \
    Severity: 0 \
    Description: Attempted to delete a franchise through curl commands with a diner account. \
    Images: \
    <img src="../penetrationTestsImages/peerAttack4_Spencer.png"> \
    Corrections: Attack failed; no corrections needed.

5.  Date: December 7, 2026
    Target: https://pizza.puroguramu.click/ \
    Classification: Insecure Design \
    Severity: 0 \
    Description: Attempted to purchase a pizza with a negative price using curl commands. \
    Images: \
    <img src="../penetrationTestsImages/peerAttack5_Spencer.png"> \
    Corrections: Attack failed; no corrections needed.

### Denise

1.  Date: December 7, 2026 \
    Target: pizza.spencerhill.click \
    Classification: Injection \
    Severity: 0 - Unsuccessful \
    Description: Attempted to inject SQL into the user update menu to change the admin password \
    Images: \
    <img src="../penetrationTestsImages/SQL_Injection_Denise.png" width="50%"> \
    Corrections: None, attack was unsuccessful

2.  Date: December 7, 2026 \
    Target: pizza.spencerhill.click \
    Classification: Identification and Authentication Failures \
    Severity: 0 - Unsuccessful \
    Description: Attempted to brute force login to admin profile using default auth and common passwords. \
    Images: \
    <img src="../penetrationTestsImages/Brute_force_Denise.png" width="50%"> \
    Corrections: None, attack was unsuccessful

3.  Date: December 7, 2026 \
    Target: pizza.spencerhill.click \
    Classification: Identification and Authentication Failures \
    Severity: 0 - Unsuccessful \
    Description: Attempted to gain admin token with empty password login \
    Images: \
    <img src="../penetrationTestsImages/Missing_password_Denise.png" width="75%"> \
    Corrections: None, attack was unsuccessful

4.  Date: December 7, 2026 \
    Target: pizza.spencerhill.click \
    Classification: Broken Access Control \
    Severity: 0 - Unsuccessful \
    Description: Attempted to delete a franchise as an unauthenticated user, and as an authenticated diner \
    Images: \
    <img src="../penetrationTestsImages/delete_franchises_Denise.png" width="50%"> \
    Corrections: None, attack was unsuccessful

5.  Date: December 7, 2026 \
    Target: pizza.spencerhill.click \
    Classification: Insecure Design \
    Severity: 0 - Unsuccessful \
    Description: Attempted to edit the price of a pizza to take bitcoin from the store \
    Images: \
    <img src="../penetrationTestsImages/change_price_Denise.png" width="50%"> \
    Corrections: None, attack was unsuccessful

## Summary of Learnings

Penetration testing is crucial to understanding the boundaries of your application’s vulnerabilities and error handling. It allows you to make mistakes within a testing development environment before someone else takes advantage of those vulnerabilities in the production environment. It requires a good understanding of your code and endpoints, but is worth taking the time to do even if you have no serious vulnerabilities as it forces you to get to know your codebase. Unknown vulnerabilities you didn’t intend to attack can also present themselves so long as the testing is effective. Even ‘small’ openings for attacks can be devastating to your website and its clientele, if not found, such as negative prices. Doing your own penetration testing and getting advice/penetration testing from a trusted peer is important to not let any vulnerabilities through the cracks.
