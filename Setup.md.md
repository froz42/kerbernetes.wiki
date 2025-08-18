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

