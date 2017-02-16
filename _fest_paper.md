# Steps

## Restructuring

 * create modal logic kernel
 * use LMFsf->LKF FPC to translate a proof found on this kernel to LKF
 * generate kernels and fpcs for the other layers
 * proof flow: we write an FPC for a certain proof format to LMF* kernel. If somebody requires more trust, he can use a chain of the above fpcs to get a final LKF proof.

### LMFsf kernel

 * syntax file for modal logic
 * Negri's focus sequent calculus
 * write FPC from proofs in Negri's focus sequent calculus to LKF