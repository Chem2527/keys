
# Managing Java Trust Store on RHEL


## 1. Update System and Install Java
Shellyum update -yyum install java-11-openjdk -yyum install javajava -versionShow more lines
Verify Java is installed correctly.

2. Create a Directory for Trust Store
Shellmkdir demoTScd demoTS/Show more lines

3. Generate a New Keystore and Key Pair
Shellkeytool -genkey -alias demokey -keystore demoTS.jks -storepass changeit -keyalg RSAShow more lines

Alias: demokey
Keystore: demoTS.jks
Password: changeit (replace with a strong password)
Follow prompts for CN, OU, O, L, ST, C. If correct, type yes.


4. Export Public Certificate
Shellkeytool -export -alias demokey -keystore demoTS.jks -storepass changeit -file demoCert.cerShow more lines
This creates demoCert.cer (public certificate).

5. View Certificate
Shellcat demoCert.cerShow more lines

6. Import Certificate into Keystore
Shellkeytool -import -alias demoCert -file demoCert.cer -keystore demoTS.jks -storepass changeitShow more lines
This adds a trusted certificate entry.

7. List Keystore Entries
Shellkeytool -list -keystore demoTS.jks -storepass changeitShow more lines

8. Delete an Alias
Shellkeytool -delete -alias demoCert -keystore demoTS.jks -storepass changeitShow more lines

9. Verify After Deletion
