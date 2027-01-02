# Specs — index

The specs of what this repository does: the spec answers *why*, the code answers *what*. Paths and method are those of
GuestFlow ([specs/README.md](https://github.com/adn-dev-adrien/guestFlow/blob/master/specs/README.md)); a spec cited but absent here is one of GuestFlow.
Paths `server/src/plugins/…` and `client/src/plugins/…` are where GuestFlow lays this repository.

## plugins

- `meetch-cancellation-insurance` — Meetch insurance: whole booking insured at Meetch's premium (commission read-out), subscription once the payment is reconciled, changed and refundable amounts sent, fiche status, notice link and e-mail variable. Code: `server/src/plugins/meetch/`, `server/src/domains/catalogue/utils/quotePostProcessors.js` (`insuranceOffer`).
