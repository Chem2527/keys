
# Managing Java Trust Store on RHEL


## 1. Update System and Install Java
```
yum update -y
yum install java
java -version
```

- Verify Java is installed correctly.

## 2. Create a Directory for Trust Store
```
mkdir demoTS
cd demoTS
```

## 3. Generate a New Keystore and Key Pair
```
keytool -genkey -alias demokey -keystore demoTS.jks -storepass changeit -keyalg RSA

- Alias: demokey
- Keystore: demoTS.jks
- Password: changeit (replace with a strong password)
- Follow prompts for CN, OU, O, L, ST, C. If correct, type yes.
```

## 4. Export Public Certificate
```
keytool -export -alias demokey -keystore demoTS.jks -storepass changeit -file demoCert.cer
```
- This creates demoCert.cer (public certificate).



## 5. Import Certificate into Keystore
```
keytool -import -alias demoCert -file demoCert.cer -keystore demoTS.jks -storepass changeit
```
- This adds a trusted certificate entry.

## 6. List Keystore Entries
```
keytool -list -keystore demoTS.jks -storepass changeit
```

## 7. Delete an Alias
```
keytool -delete -alias demoCert -keystore demoTS.jks -storepass changeit
```

