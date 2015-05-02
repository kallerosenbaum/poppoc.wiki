# Improvements and security issues

## Keep PoPs out of the blockchain

### The problem
If someone takes a PoP and maliciously publishes it on the bitcoin network, it could actually end up on the blockchain. If the proven transaction is on the blockchain, this problem can occur in the case of a reorg. If the proven transaction is 0-conf, then there is an extremely high risk that the PoP ends up on the blockchain. I still want the PoP to be a valid transaction, because it makes creating and validating PoPs simpler. So how can we ensure that PoPs never end up on the blockchain, or don't cause any big harm if they do?

#### Use a non-existing version
Set the 4 version bytes to a version that don't exist for bitcoin transactions. For example 88888888. 
This would work as long as the non-existing version is non-existing. A solution like this would require transaction validation code and Transaction generating code to change in order to validate PoPs. This may not be a problem but it sure causes friction in adoption.

#### Add output to self
Another approach (as suggested by Magnus Andersson on the Linköping Bitcoin Meetup) would be that the wallet add another output to an address of choice and put all value to that output, thus giving nothing to miners or the OP_RETURN output. 
* The incentives for miners to include the PoP would be less that the incentives to include the proven transaction. This is because of the 0 fee of the PoP. The proven transaction may also have 0 fee, in which case the incentives are equal. Even then, the proven transaction have probably reached the network first, and would be included first because of that.
* Even if the PoP ends up on the blockchain the value would be transferred to the wallet again. No harm done, apart from a slight  when you discover that your funds were transferred to your own wallet instead of the merchant.

## Versioning
To make PoP extendable, some sort of version attribute is needed. Martin Lie on the dev-list suggested that we put a version attribute right after the PoP literal. To make room for it we reduce the nonce to 4 bytes or reduce the "PoP" literal to 2, 1 or zero bytes. I think versioning is a good thing and I don't think we should reduce the size of the nonce. I think we should consider removing the PoP literal (see below) altogether to make room for a 2 byte version and make the nonce one byte bigger. 
 
## Transaction malleability
A wallet might want to create a PoP for a transaction T that has changed since the wallet created it, meaning that . The server wou

## Remove "PoP" literal from output
Harder to identify the PoP as a PoP
## Change name?
