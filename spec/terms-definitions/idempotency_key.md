[[def: idempotency key, Idempotency key, idempotency keys]]

~ The string carried in the `idempotencyKey` member of a *Trust Task document* that names one logical operation across every document a *producer* issues to request it. Unlike the *document identifier*, which names one document, an *idempotency key* is shared by every attempt at the same operation, and a *consumer* performs the operation at most once per key within the scope of [The `idempotencyKey` Member](#the-idempotencykey-member).
