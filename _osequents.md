### Ordinary Sequents for K

* We get a OSequent certificate containing a tree similar to single-foc (with index + optional index per node), but with an lmf-star state and with optional value containing a list of indices.
 * Since we do not have nodes for diamonds (exists) we will do the opposite
 * for boxes, the optional will contain the indices of all diamonds
 * for init, it will contain one value as before
* Each rule, except decide, just create an LMF* certificate which replaces the OSequent node with LMF* node
 * using values for H, F and MFI from the state, note that we do not change any of this values except on decide
 * copying index and optional index from node. This works for all cases except for boxes, where we just need
to ignore the optional index (which will be used to create diamond nodes in the box decide)
* decide on everything except a forall, translate nodes to lmf* as above except that some nodes will already be in lmf* format (exists nodes) and for them, we dont set previous values for H, F and MFI
* decide on forall also needs to create exists nodes, since they do not exists in OSequents
 * use optional indices to create recursively all missing nodes
 * give them the same MFI using a new index
 * give them the same H as the H of the box state
 * give them the same F as the index of the box
 * create indices for them based on their own indices and the one of the box
 * they do not have optional index
 * the only H which changes is the one on the last diamond, which is set to the index of the box
