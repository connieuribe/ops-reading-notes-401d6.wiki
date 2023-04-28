# Public Key Infrastructure (PKI)
[What is Public Key Infrastructure (PKI)](https://www.ssh.com/pki/)
1. Name the three main components which make up PKI.
- Public key, private key and CA
2. How would you explain, to a non-technical friend, the role PKI plays in protecting traffic between your browser and a web server.
- PKI is like having a special lock and key system for messages to make sure only the intended recipient can read them. If you send a message to a friend, you use their public key to lock the message. This means that only your friend can use their private key to open the message. And because their private key is secrete, no one else can unlock and read the message. 
3. What is the main weakness of the PKI architecture?
- Public Key Infrastructure (PKI) is that it relies on the security and authenticity of the private keys. If a private key is compromised or stolen, an attacker can use it to decrypt sensitive information or impersonate the key owner. Another weakness happen when sometimes certificate authorities create or are coerced to create certificates for parties they have no business vouching for. Intelligence agencies can also use fraudulent certificates for espionage, malware injection, and forging messages or evidency to disrupt or discredit adversaries. 