# Use artifacts

Maven repository URL: https://maven.aksw.org/archiva/

# Deploy artifacts

### 1. AKSW account

An AKSW account is required to deploy artifacts.

### 2. Setup: Maven master password

Create a master password using `mvn --encrypt-master-password`.

Add the generated password in `~/.m2/settings-security.xml` using the following format:

```
<settingsSecurity>
  <master>{myGeneratedMasterPassword}</master>
</settingsSecurity>
```

### 3. Setup: Encrypted AKSK password

Encrypt your AKSW password using `mvn --encrypt-password`.

Add your login and encrypted password tp `~/.m2/settings.xml` using the following format:

```
<servers>
	<server>
		<id>maven.aksw.internal</id>
		<username>AkswLogin</username>
		<password>{myEnkryptedAkswPassword}</password>
	</server>
	<server>
		<id>maven.aksw.snapshots</id>
		<username>AkswLogin</username>
		<password>{myEnkryptedAkswPassword}</password>
	</server>
</servers>
```