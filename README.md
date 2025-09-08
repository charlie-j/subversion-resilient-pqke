This folder contains the several CryptoVerif models and proofs for the "Subversion resilient post-quantum key-exchanges" paper.

Each model can be executed with CryptoVerif with `cryptoverif model.ocv`, after installing CryptoVerif following https://bblanche.gitlabpages.inria.fr/CryptoVerif/. Models have been test with CryptoVerif version 2.11.

For each file, we provide at its end the expected result from CryptoVerif along with the runtime.

The subfolder  `DH-RKEM` proves the validity of the DH based instantiation, and contains the file `DH-based-RIND-CPA.ocv`, which proves RIND-CPA-b, which corresponds to Theorem 2 (with Lemma 1).


The other files are about the security of our protocol, corresponding to Theorem 8:
 * `AKE-withoutRFI.ocv` shows the security of the key-exchange without a RFI but no subversion of the initiator.
 * `AKE-withRFI-securing-auth.ocv` shows that the RFI is securing and authenticating, even with subversion.
 * `AKE-obliviousness-with-withoutRFI.ocv` shows the obliviousness of the key exchange, that is that the two scenarios with or without the RFI are indistinguishable.


Note that for technical reasons, CryptoVerif has difficulties directly applying the RINDCPA property. We thus define an intermediate property, split-RIND-CPA, which is trivially implied from RIND-CPA, where instead of having a single oracle that returns the resulting pair `(ct,secret)` to a call to KEM.encaps, we have one dedicated oracle that returns `ct` and one dedicated oracle which returns `secret`.

