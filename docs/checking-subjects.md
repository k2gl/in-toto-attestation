# Checking an attested artifact

An in-toto statement describes one or more subjects. For an artifact acceptance
policy, verify the enclosing DSSE signature using a trusted verifier first, then
check the authenticated predicate type and subject digest.

```php
use K2gl\Dsse\Envelope;
use K2gl\InToto\Statement;

$envelope = Envelope::fromJson($envelopeJson);
$envelope->verify($trustedVerifier);
$statement = Statement::fromEnvelope($envelope);

if ($statement->predicateType !== 'https://slsa.dev/provenance/v1') {
    throw new UnexpectedValueException('Unexpected predicate type');
}

$digest = hash('sha256', $artifactBytes);
$matches = false;

foreach ($statement->subject as $subject) {
    if ($subject->name === $expectedName && $subject->hasDigest('sha256', $digest)) {
        $matches = true;
        break;
    }
}

if (! $matches) {
    throw new UnexpectedValueException('Artifact is missing from the statement');
}
```

Check every artifact required by your policy, and validate the authenticated
predicate according to its specification. Prefer the current Statement v1 schema
when issuing new attestations. Use the decoded `version` to apply any compatibility
policy required for older statements.
