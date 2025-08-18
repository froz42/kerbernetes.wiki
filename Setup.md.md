# Setting Up Kerbernetes

The first step in deploying **Kerbernetes** like any SPNEGO-enabled server—is configuring **DNS records** and generating a **keytab**.

## DNS Configuration

To ensure proper Kerberos authentication, you’ll need both forward and reverse DNS records.

1. **Forward DNS (A record)**
   Create an `A` record that maps your Kerbernetes hostname to the IP address of your HTTP load balancer.

   Example (`10.51.3.1` as the load balancer IP):

   ```bash
   $ dig kerbernetes.example.com
   kerbernetes.example.com.  60  IN  A   10.51.3.1
   ```

2. **Reverse DNS (PTR record)**
   If reverse DNS checks are enforced by your Kerberos setup, you must also configure a `PTR` record that resolves the IP back to the hostname.

   Example:

   ```bash
   $ dig -x 10.51.3.1
   1.3.51.10.in-addr.arpa.  60  IN  PTR  kerbernetes.example.com.
   ```

Once both forward and reverse lookups resolve consistently, you can proceed to create and configure the Kerberos keytab.

Got it 👍 I’ll keep your existing doc as-is and just add **two new subsections** for generating the keytab — one for MIT Kerberos and one for FreeIPA.

---

### Keytab Creation with MIT Kerberos

1. **Create a host principal**

   ```bash
   kadmin.local -q "addprinc -randkey host/kerbernetes.example.com@EXAMPLE.COM"
   ```

2. **Create a service principal for HTTP**

   ```bash
   kadmin.local -q "addprinc -randkey HTTP/kerbernetes.example.com@EXAMPLE.COM"
   ```

3. **Export the principals to a keytab**

   ```bash
   kadmin.local -q "ktadd -k /tmp/kerbernetes_krb5.keytab HTTP/kerbernetes.example.com@EXAMPLE.COM"
   ```

### Keytab Creation with FreeIPA

1. **Add the host to FreeIPA**

   ```bash
   ipa host-add kerbernetes.example.com --ip-address=10.51.3.1
   ```

2. **Add the HTTP service principal**

   ```bash
   ipa service-add HTTP/kerbernetes.example.com
   ```

3. **Retrieve the keytab**

   ```bash
   ipa-getkeytab -s ipa.example.com \
     -p HTTP/kerbernetes.example.com@EXAMPLE.COM \
     -k /etc/krb5.keytab
   ```


### Keytab Creation with Active Directory

I don't know how to do it. Contributions are welcomes

## Creating Secrets

### Kerberos Keytab Secret

Kerbernetes requires a Kerberos keytab to authenticate against the KDC. Create a Kubernetes secret that contains your keytab file (`krb5.keytab`).

```bash
kubectl create secret generic krb5-keytab \
  --from-file=krb5.keytab=/etc/krb5.keytab
```

Make sure the name of this secret matches the value of `secrets.keytabSecret` in your Helm chart configuration (default: `krb5-keytab`).

---

### Optional: LDAP Bind Secret

If LDAP integration is enabled and a bind DN/password is required, create a secret containing the bind password:

```bash
kubectl create secret generic ldap \
  --from-literal=bindPassword='supersecretpassword'
```

This secret should match the value of `secrets.ldapSecret` in your Helm chart configuration (default: `ldap`).

---

## Example `values.yaml` (with OpenLDAP and Ingress)

Below is a sample configuration file to deploy Kerbernetes with **OpenLDAP** integration and an **Ingress** resource:

```yaml
replicaCount: 1

image:
  repository: ghcr.io/froz42/kerbernetes
  tag: v0.0.12
  pullPolicy: IfNotPresent

service:
  type: ClusterIP
  port: 3000

secrets:
  keytabSecret: krb5-keytab
  ldapSecret: ldap

ldap:
  enabled: true
  url: ldap://openldap.default.svc.cluster.local:389
  baseDN: dc=example,dc=com
  userBaseDN: ou=users,dc=example,dc=com
  userFilter: "(uid=%s)"
  groupBaseDN: ou=groups,dc=example,dc=com
  groupFilter: "(member=%s)"
  bindDN: cn=read,dc=example,dc=com

ingress:
  enabled: true
  annotations:
    kubernetes.io/ingress.class: traefik
  hosts:
    - host: kerbernetes.example.com
      paths:
        - path: /
          pathType: Prefix
  tls:
    - hosts:
        - kerbernetes.example.com
      secretName: kerbernetes-tls
```

You can install using:

```bash
helm repo add froz42 oci://ghcr.io/froz42/kerbernetes
helm install kerbernetes froz42/kerbernetes -f values.yaml
```


