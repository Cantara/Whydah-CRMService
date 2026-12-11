---
name: whydah-crmservice-external-domain-model
description: Explains that Whydah-CRMService owns no Customer/EmailAddress/PhoneNumber/DeliveryAddress classes of its own — they're all `net.whydah.sso.extensions.crmcustomer.types.*`, physically defined in the Whydah-TypeLib artifact and pulled in transitively through the `Whydah-Java-SDK` dependency pinned by the `whydah.sdk.version` pom property. Use this when asked to "add a field to the Customer model" or "find the Customer class" in this repo, when a getter/setter you expect isn't on these types, or when deciding which repo/pom property actually controls the domain model's shape.
---

# Whydah-CRMService's domain model lives in Whydah-TypeLib, not here

There is no `Customer.java`, `EmailAddress.java`, `PhoneNumber.java` or `DeliveryAddress.java`
anywhere under `src/` in this repo (`grep -rn "class Customer"` etc. turns up nothing). Every
place this repo touches a customer record, it imports the type straight from the SDK:

```java
import net.whydah.sso.extensions.crmcustomer.types.Customer;
import net.whydah.sso.extensions.crmcustomer.types.EmailAddress;
import net.whydah.sso.extensions.crmcustomer.types.PhoneNumber;
import net.whydah.sso.extensions.crmcustomer.types.DeliveryAddress;
```

Call sites: `CustomerRepository`, `CreateCustomerHandler`, `UpdateCustomerHandler`
(package `net.whydah.crmservice.customer`), and `EmailVerificationHandler` /
`PhoneVerificationHandler` (package `net.whydah.crmservice.verification`). If you're asked to
"add a field to the Customer model" or go looking for "the Customer class", **this repo is the
wrong place to add it** — stop and go to the SDK/TypeLib repo instead.

## Where the classes actually are, and why `pom.xml` doesn't show it directly

`pom.xml` only declares one Whydah dependency:

```xml
<whydah.sdk.version>3.1.14</whydah.sdk.version>
...
<dependency>
    <groupId>net.whydah.sso</groupId>
    <artifactId>Whydah-Java-SDK</artifactId>
    <version>${whydah.sdk.version}</version>
</dependency>
```

But `net.whydah.sso.extensions.crmcustomer.types.*` is **not** in the `Whydah-Java-SDK` jar
itself (verified by extracting `Whydah-Java-SDK-3.1.14.jar` — the only `crmcustomer` package in
there is `net.whydah.sso.commands.extensions.crmapi`, the HTTP command classes, not the type
definitions). The actual `Customer`/`EmailAddress`/`PhoneNumber`/`DeliveryAddress` classes live in
**Whydah-TypeLib**, which `Whydah-Java-SDK`'s own POM pulls in transitively:

```xml
<!-- inside Whydah-Java-SDK-3.1.14.pom -->
<whydah-typelib-version>3.0.21</whydah-typelib-version>
<dependency>
    <groupId>net.whydah.sso</groupId>
    <artifactId>Whydah-TypeLib</artifactId>
    <version>${whydah-typelib-version}</version>
</dependency>
```

This means **this repo has no direct control over which TypeLib version it gets.** Bumping
`whydah.sdk.version` in this pom changes the domain model indirectly, by changing which
`Whydah-Java-SDK` release — and therefore which `Whydah-TypeLib` release — gets resolved. If a
field's behavior changes, check the TypeLib version a given `whydah.sdk.version` actually
resolves (`mvn dependency:tree | grep TypeLib`, or inspect that SDK version's POM for
`whydah-typelib-version`), not just the SDK changelog.

## The real shape of the types (from `Whydah-TypeLib-3.0.21.jar`, `javap -p`)

```java
public class Customer {
    // id, firstname, middlename, lastname, sex, birthdate,
    // defaultEmailLabel, emailaddresses, defaultPhoneLabel, phonenumbers,
    // defaultAddressLabel, deliveryaddresses
    public String getId(); public void setId(String);
    public String getFirstname(); public void setFirstname(String);
    public String getMiddlename(); public void setMiddlename(String);
    public String getLastname(); public void setLastname(String);
    public String getSex(); public void setSex(String);
    public Date getBirthdate(); public void setBirthdate(Date);
    public String getDefaultEmail();              // no setter — derived, not stored directly
    public String getDefaultEmailLabel(); public void setDefaultEmailLabel(String);
    public Map<String, EmailAddress> getEmailaddresses(); public void setEmailaddresses(...);
    public String getDefaultPhoneLabel(); public void setDefaultPhoneLabel(String);
    public Map<String, PhoneNumber> getPhonenumbers(); public void setPhonenumbers(...);
    public String getDefaultAddressLabel(); public void setDefaultAddressLabel(String);
    public Map<String, DeliveryAddress> getDeliveryaddresses(); public void setDeliveryaddresses(...);
}

public class EmailAddress {
    public EmailAddress(String emailaddress, String tags, boolean verified);
    public String getEmailaddress(); public void setEmailaddress(String);
    public String getTags(); public void setTags(String);     // free-text tag string, see TagsParser below
    public boolean isVerified(); public void setVerified(boolean);
}

public class PhoneNumber {
    public PhoneNumber(String phonenumber, String tags, boolean verified);
    public String getPhonenumber(); public void setPhonenumber(String);
    public String getTags(); public void setTags(String);
    public boolean isVerified(); public void setVerified(boolean);
}

public class DeliveryAddress {
    public DeliveryAddress(String addressLine1, String addressLine2, String postalcode, String postalcity);
    public String getAddressLine1(); public void setAddressLine1(String);
    public String getAddressLine2(); public void setAddressLine2(String);
    public String getPostalcode(); public void setPostalcode(String);
    public String getPostalcity(); public void setPostalcity(String);
}
```

Every one of `Customer`'s three collection fields is a plain `Map<String, X>` keyed by a
caller-chosen free-text label (e.g. `"home"`, `"work"`, `"hjemme"`, `"jobb"` — see
`JsonSerializationTest.createExampleCustomerAndCheckJson`), not a list and not an enum. The
`defaultEmailLabel`/`defaultPhoneLabel`/`defaultAddressLabel` fields are just one of those map
keys recorded separately — nothing in `Customer` enforces that the "default" label actually
exists in the corresponding map.

**Internally these fields are DDD value-object wrappers**
(`net.whydah.sso.ddd.model.customer.FirstName`, `.CustomerId`, `.Tags`, `.AddressLine1`, etc. —
also in TypeLib, package `net.whydah.sso.ddd.model.customer`/`...user`), but every public
getter/setter on `Customer`/`EmailAddress`/`PhoneNumber`/`DeliveryAddress` is typed as plain
`String`/`Date`/`boolean`/`Map`. This repo never touches the wrapper types directly — Jackson's
bean-style serialization in `CustomerRepository` (`jsonMapper.writeValueAsString(customer)` /
`jsonMapper.readValue(..., Customer.class)`) round-trips through the public String/Map API only.
Don't assume you can construct or inspect a `CustomerId`/`FirstName`/etc. from this repo's code —
there's no reference to those wrapper classes anywhere under `src/`.

## What this repo does NOT use from the SDK/TypeLib, even though it's available

- `net.whydah.sso.extensions.crmcustomer.mappers.CustomerMapper` and
  `net.whydah.sso.extensions.crmcustomer.helpers.*` (`MapKeyValidator`, `JsonDateSerializer`,
  `JsonDateDeserializer`) exist in Whydah-TypeLib 3.0.21 but have zero references anywhere in
  this repo (`grep -rn "CustomerMapper\|crmcustomer.mappers\|crmcustomer.helpers" src` is empty).
  Don't assume CRMService goes through `CustomerMapper` for (de)serialization — it uses a bare
  `new ObjectMapper()` directly on `Customer`, bypassing whatever that mapper does.
- `net.whydah.sso.commands.extensions.crmapi.*` (`CommandCreateCRMCustomer`,
  `CommandGetCRMCustomer`, `CommandUpdateCRMCustomer`, `CommandVerifyEmailByToken`,
  `CommandVerifyPhoneByPin`, `CommandSendEmailVerificationToken`,
  `CommandSendPhoneVerificationPin`, `CommandVerifyDeliveryAddress`, plus the two
  `*ProfileImage` variants) live in `Whydah-Java-SDK` itself, not TypeLib — these are HTTP client
  commands for calling a CRM-capable service *from the outside*. CRMService doesn't call these
  (it *is* the server these would call); it only reaches into the `crmcustomer.types` package for
  the plain data classes. If you see one of these `Command*` classes mentioned in SDK docs and
  go looking for where CRMService invokes it, stop — it doesn't.

## Why this matters for cross-repo changes

If a required field, validation rule, or new address/contact type needs to be added to the
customer domain model, that change belongs in **Whydah-TypeLib**
(`net.whydah.sso.extensions.crmcustomer.types`), gets released as part of a `Whydah-Java-SDK`
version, and only then becomes visible here by bumping `whydah.sdk.version` in this pom —
there is no local subclass, wrapper, or DTO in Whydah-CRMService to patch instead. Conversely, a
bug that looks like "the Customer JSON has a wrong field name/type" is a TypeLib bug, not a
CRMService bug, even though the symptom (a malformed `customers.data` row) surfaces here — see
the `whydah-crmservice-customer-data-storage` skill for how that JSON blob is actually stored,
once you've confirmed the shape itself comes from TypeLib.
