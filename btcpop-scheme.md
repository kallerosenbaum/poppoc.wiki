# URI scheme for Proof of Payment requests

## Abstract

This is a proposal for a URI scheme to be used in the Proof of Payment
process.

## Motivation

To make a proof of payment, the party that wants the proof needs to
transfer a Proof of Payment request to the wallet software of the
other party. To make that transfer easy, a new URI scheme representing
the PoP request is proposed. This URI can then be encoded in QR images
or sent over NFC in order to transfer it to the wallet. The scheme
deliberately resembles the `bitcoin:` scheme specified in BIP0021.

## Specification

The specification is the same as BIP0021, with the following
differences:

* The scheme is `btcpop` instead of `bitcoin`
* A mandatory `p` parameter is containing the destination for the
  PoP. This could be a https: URL, a bluetooth address or even a
  mailto: URI.
* A mandatory `n` parameter whose value represents the nonce is a 
  Base58 encoded unsigned integer.
* An optional `txid` parameter containing the Base58 encoded hash of 
  the transaction to prove.

The value of the `p` parameter, as well as all other parameters, must
be URL-encoded with the UTF-8 character set.

All parameters except `p` and `n` are hints to the wallet on which
transaction to create a PoP for.

The extensibility of BIP0021 applies to this scheme as well. For
example, a `date` parameter or an `toaddr` parameter might be
useful. `req-*` parameters are also allowed and have obey the same rules as in BIP21, clients not supporting a `req-*` parameter MUST consider the URI invalid. 

### Keep URIs short

Implementors SHOULD keep the URIs as short as possible. This is because it makes
QR decoding more stable. A camera with a scratched lens will have troubles scanning
huge QR codes. This is why `txid` parameter is encoded in Base58 instead of the classic hex encoded string. We get away with 44 characters instead of 64. Also, the `nonce` parameter is Base58 encoded for the same reason.

## Interpretation

### Transaction hints

The wallet processing the URI must use the hints in the PoP request
to filter its transaction set. The `label`, `amount` and `message`
parameters MUST, if present in the URI, exactly match the data
associated with the original payment according to the following table:

| `btcpop:` URI parameter | `bitcoin:` URI parameter | BIP70 PaymentDetails data |
|-------------------------|--------------------------|---------------------------|
| `label`                 | `label`                  | `merchant_data`           |
| `amount`                | `amount`                 | `sum of outputs.amount`   |
| `message`               | `message`                | `memo`                    |

The `txid` parameter value MUST match the transaction hash of the payment.

The interpretation of extension parameters, both optional and req-* parameters is undefined in this specification.

After filtering, the resulting transaction set is displayed to the 
user who selects one of them to prove. If the
filtered set is empty, no transaction fits the hints and a message
about that is presented to the user. If the filtered set contains
exactly one transaction, which is preferable, that transaction can be automatically
selected.