---
title: Medien-Token
description: Medien-Token
exl-id: 7e486d2c-e078-464d-90b1-14e2cfb4d20a
product_v2:
  - id: f002a92a-b99f-47a4-90c8-65e0e415bc7a
    internal-label: Pass
source-git-commit: 6fdd77e300d01269357d7917702f31aef35d6751
workflow-type: tm+mt
source-wordcount: '726'
ht-degree: 0%
---
# Medien-Token {#media-tokens}

>[!IMPORTANT]
>
> Der Inhalt dieser Seite dient nur zu Informationszwecken. Die Verwendung dieser API erfordert eine aktuelle Lizenz von Adobe. Eine unbefugte Nutzung ist nicht zulässig.

Das Medien-Token ist ein Token, das von der Adobe Pass-Authentifizierung [REST API V2](/help/authentication/integration-guide-programmers/rest-apis/rest-api-v2/rest-api-v2-overview.md) nach einer Autorisierungsentscheidung generiert wird, die darauf abzielt, Anzeigezugriff auf geschützte Inhalte (Ressourcen) zu gewähren.

Das Medien-Token ist für einen begrenzten und kurzen Zeitraum (standardmäßig 7 Minuten) gültig, der zum Zeitpunkt der Ausgabe angegeben ist. Dadurch wird der Zeitraum angegeben, bevor es von der Client-Anwendung überprüft und verwendet werden muss. Das Medien-Token ist auf die einmalige Verwendung beschränkt und darf nie zwischengespeichert werden.

Das Medien-Token besteht aus einer signierten Zeichenfolge, die auf der als Klartext gesendeten Public Key Infrastructure (PKI) basiert. Mit dem PKI-basierten Schutz wird das Token mit einem asymmetrischen Schlüssel signiert, der von einer Zertifizierungsstelle (Certification Authority, CA) an Adobe ausgegeben wird.

Das Medien-Token wird an den Programmierer übergeben, der es mithilfe des Media Token Verifier validiert, bevor der Video-Stream gestartet wird, um die Zugriffssicherheit für diese Ressource sicherzustellen.

Der Media Token Verifier ist eine von der Adobe Pass-Authentifizierung verteilte Bibliothek, die die Authentizität eines Medien-Tokens überprüft.

## Medien-Token-Verifizierer {#media-token-verifier}

Um den sicheren Zugriff vor dem Initiieren des Video-Streams sicherzustellen, empfiehlt die Adobe Pass-Authentifizierung, dass Programmierer das Medien-Token an ihren eigenen Backend-Service senden, der die Media Token Verifier-Bibliothek integriert. Die Time-to-Live (TTL) des Medien-Tokens wurde entwickelt, um potenzielle Probleme mit der Uhrensynchronisierung zwischen dem Token-generierenden Server und dem validierenden Server zu berücksichtigen.

Die Adobe Pass-Authentifizierung rät dringend davon ab, das Medien-Token zu analysieren und seine Daten direkt zu extrahieren, da das Token-Format nicht garantiert ist und sich in Zukunft ändern kann. Die Media Token Verifier-Bibliothek sollte das einzige Tool sein, das zum Analysieren des Token-Inhalts verwendet wird.

Laden Sie die Media Token Verifier-Bibliothek über den folgenden Link herunter:

* https://tve.zendesk.com/hc/en-us/articles/204963159-Media-Token-Verifier-library

Die Media Token Verifier-Bibliothek erfordert Java-Version 8 oder höher und unterstützt die Verwendung eines bevorzugten JCE-Anbieters (Java Cryptography Extension) für den Signaturalgorithmus (`SHA256WithRSA`).

Die Verteilung von Media Token Verifier umfasst:

* Öffentlicher Adobe-Schlüssel.
* Token Verification API (`ITokenVerifier.java`).
* Referenzimplementierung (`com.adobe.entitlement.test.EntitlementVerifierTest.java`).
* Zertifikatschlüsselspeicher (`media_token_keystore.jks`).
* Laufzeitabhängigkeiten in `mediatoken-verifier-VERSION-application-with-dependencies.jar`. Die dünne `mediatoken-verifier-VERSION.jar` erfordert diese Abhängigkeiten separat.

>[!IMPORTANT]
> 
> Das Standardkennwort für den enthaltenen Zertifikatschlüsselspeicher lautet `123456`.

>[!IMPORTANT]
>
> Die von der REST-API V1 und V2 zurückgegebene `serializedToken` ist Base64-kodiert. Decodieren Sie sie als UTF-8, bevor Sie sie an `getInstance(...)` übergeben. Andernfalls gibt die Überprüfung `INVALID_SIGNATURE` zurück. Im folgenden Beispiel wird der kodierte Wert akzeptiert und diese Dekodierung wird durchgeführt.

### Methoden {#methods}

Die `ITokenVerifier`-Schnittstelle definiert die folgenden Methoden:

* Die `isValid()` Methode, die zum Überprüfen des Medien-Tokens verwendet wird. Sie akzeptiert ein einziges Argument, die [Ressourcenkennung](/help/authentication/integration-guide-programmers/features-standard/entitlements/decisions.md#resource-identifier). Wenn die angegebene Ressourcenkennung `null` ist, validiert die Methode nur die Authentizität und den Gültigkeitszeitraum des Medien-Tokens.

  Die `isValid()`-Methode gibt einen der folgenden Statuswerte zurück:

  | Status | Bedeutung |
  |----------------------|-------------------------------------------|
  | VALID_TOKEN | Token-Validierungen erfolgreich |
  | INVALID_TOKEN_FORMAT | Tokenformat ungültig |
  | INVALID_SIGNATURE | Token-Authentifizierung konnte nicht validiert werden |
  | TOKEN_EXPIRED | Token-TTL ist ungültig |
  | INVALID_RESOURCE_ID | Token für angegebene Ressource ungültig |
  | ERROR_UNKNOWN | Token wurde noch nicht validiert |

* Die `getResourceID()` Methode, die verwendet wird, um die Ressourcenkennung abzurufen, die mit dem Medien-Token verknüpft ist, und sie mit der Kennung zu vergleichen, die von der Autorisierungsentscheidungs-Antwort zurückgegeben wird.

* Die `getTimeIssued()` Methode, die zum Abrufen des Zeitpunkts verwendet wird, zu dem das Medien-Token ausgegeben wurde.

* Die `getTimeToLive()` Methode zum Abrufen der TTL des Medien-Tokens in Millisekunden.

* Die `getUserSessionGUID()` Methode zum Abrufen einer anonymisierten GUID, die von der MVPD festgelegt wird.

* Die `getMvpdId()` Methode, die zum Abrufen der Kennung der MVPD verwendet wird, die den Benutzer authentifiziert hat.

* Die `getProxyMvpdId()` Methode, die zum Abrufen der Kennung der Proxy-MVPD verwendet wird, die den Benutzer authentifiziert hat.

### Beispiel {#sample}

Das Archiv „Media Token Verifier“ enthält eine Referenzimplementierung (`com.adobe.entitlement.test.EntitlementVerifierTest.java`) und ein Beispiel für den Aufruf der API mit der Testklasse. Dieses Beispiel (`com.adobe.entitlement.test.EntitlementVerifierTest.java`) veranschaulicht die Integration der Media Token Verifier-Bibliothek in einen Media-Server.

```JAVA
package com.adobe.entitlement.test;

import com.adobe.entitlement.verifier.CryptoDataHolder;
import com.adobe.entitlement.verifier.ITokenVerifier;
import com.adobe.entitlement.verifier.ITokenVerifierFactory;
import com.adobe.entitlement.verifier.SimpleTokenPKISignatureVerifierFactory;
import com.adobe.entitlement.verifier.SignatureVerificationCredential;
import java.io.InputStream; 
import java.nio.charset.StandardCharsets;
import java.util.Base64;

public class EntitlementVerifierTest { 
    String mRequestorID = null;
    String mTokenToVerify = null;
    String mPathToCertificate = null;
    String mKeystoreType = null;
    String mKeystorePasswd = null;
    String mResourceID = null;

    public static void main(String[] args) { 
        if (args == null || args.length < 2 ) {
            System.out.println("Incorrect args: Usage: EntitlementVerifierTest requestorID tokenToVerify [resourceID]");
            return;
        } 
        String requestorID = args[0];
        String tokenToVerify = args[1];
        String pathToCertificate = "media_token_keystore.jks"; // the default keystore provided in the entitlement jar 
        String keystoreType = "jks";
        String keystorePasswd = "123456"; // password for the default keystore 
        if (requestorID == null || tokenToVerify == null) {
            System.out.println("One or more arguments is null");
            return;
        } 
        tokenToVerify = new String(Base64.getDecoder().decode(tokenToVerify),
                StandardCharsets.UTF_8);
        System.out.println("RequestorID: " + requestorID);
        System.out.println("cert: " + pathToCertificate);
        System.out.println("keystoretype: " + keystoreType);
        String resourceID = null;
        if (args.length > 2) {
            resourceID = args[2];
        }
        System.out.println("Resource ID: " + resourceID);
        EntitlementVerifierTest verifier = new EntitlementVerifierTest(requestorID,
            tokenToVerify, pathToCertificate, keystoreType, keystorePasswd, resourceID);
        verifier.verifyToken();
    } 

    protected EntitlementVerifierTest(String inRequestorID,
                                      String inTokenToVerify,
                                      String inPathToCertificate,
                                      String inKeystoreType,
                                      String inKeystorePasswd, String inResourceID) {
        mRequestorID = inRequestorID;
        mTokenToVerify = inTokenToVerify;
        mPathToCertificate = inPathToCertificate;
        mKeystoreType = inKeystoreType;
        mKeystorePasswd = inKeystorePasswd;
        mResourceID = inResourceID;
    } 

    protected void verifyToken() {
        // It is expected that the SignatureVerificationCredential and 
        // CryptoDataHolder could be created at Init time in a web application 
        // and be reused for all token verifications. 
        CryptoDataHolder cryptoData = createCryptoDataHolder(mPathToCertificate, mKeystoreType, mKeystorePasswd);
        ITokenVerifierFactory tokenVerifierFactory = new SimpleTokenPKISignatureVerifierFactory();
        ITokenVerifier tokenVerifier = tokenVerifierFactory.getInstance(mRequestorID, mTokenToVerify, cryptoData);
        ITokenVerifier.eReturnValue status = tokenVerifier.isValid(mResourceID);
        System.out.println("Is token Valid? : " + status.toString());
        System.out.println("Token User ID: " + tokenVerifier.getUserSessionGUID());
        System.out.println("Token was generated at: " + tokenVerifier.getTimeIssued());

        System.out.println("Token Mvpd ID: " + tokenVerifier.getMvpdId());
        System.out.println("Token Proxy Mvpd ID: " + tokenVerifier.getProxyMvpdId());
    } 
    
    protected CryptoDataHolder createCryptoDataHolder(String pathToCertificate,
                                                      String keystoreType, String keystorePasswd) {
        SignatureVerificationCredential verificationCredential =
            readShortTokenVerificationCredential(pathToCertificate, keystoreType, keystorePasswd);
        CryptoDataHolder cryptoData = new CryptoDataHolder();
        cryptoData.setCertificateInfo(verificationCredential);
        return cryptoData;
    } 
    
    protected SignatureVerificationCredential readShortTokenVerificationCredential(String keystoreFile,
                                                                                   String keystoreType,
                                                                                   String keystorePasswd) {
        SignatureVerificationCredential cred = null; 
        if (keystoreFile != null){
            try (InputStream certInputStream =
                    EntitlementVerifierTest.class.getClassLoader().getResourceAsStream(keystoreFile)) {
                // load the keystore file 
                if (certInputStream != null) {
                    cred = new SignatureVerificationCredential(certInputStream, keystorePasswd, keystoreType);          
                }
            }
            catch (Exception e) {
                System.out.println("Error creating short token server credentials: " + e.getMessage());
            }
        }
        if (cred == null || !cred.isValid()) {
            throw new IllegalStateException("Error creating short token server credentials");
        } 
        return cred;
    } 
}
```

## REST-API V2 {#rest-api-v2}

Das Medien-Token kann mit der folgenden API abgerufen werden:

* [Abrufen von Autorisierungsentscheidungen mithilfe bestimmter MVPD](/help/authentication/integration-guide-programmers/rest-apis/rest-api-v2/apis/decisions-apis/rest-api-v2-decisions-apis-retrieve-authorization-decisions-using-specific-mvpd.md)

Weitere Informationen zur Struktur von Autorisierungsentscheidungen und Medien **Token finden Sie in** Abschnitten zu „Antwort **und** Beispiele“ der obigen API.

>[!IMPORTANT]
>
> Die Client-Anwendung muss keinen separaten Endpunkt abfragen, um die [Medien-Token](/help/authentication/integration-guide-programmers/features-standard/entitlements/media-tokens.md) abzurufen, da sie bereits in den Autorisierungsentscheidungen enthalten sind, die den Benutzerzugriff ermöglichen.

Weitere Informationen zur Integration der oben genannten API sowie dazu, wann diese integriert werden sollte, finden Sie im folgenden Dokument:

* [Grundlegender Autorisierungsfluss innerhalb der primären Anwendung](/help/authentication/integration-guide-programmers/rest-apis/rest-api-v2/flows/basic-access-flows/rest-api-v2-basic-authorization-primary-application-flow.md)

>[!MORELIKETHIS]
>
> [Häufig gestellte Fragen zur Autorisierungsphase](/help/authentication/integration-guide-programmers/rest-apis/rest-api-v2/rest-api-v2-faqs.md#authorization-phase-faqs-general)
