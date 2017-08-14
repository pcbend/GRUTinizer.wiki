Note: Almost everything written here is written clearly and succinctly in the recent GRETINA paper (D. Weisshaar et al., NIM A 847 (2017) 187-198) in the section title "Performance of GRETINA for in-beam spectroscopy at intermediate beam energies".

The achievable energy resolution for in-beam gamma spectroscopy experiments is limited by the accuracy of the determination of:
1.  the velocity of the emitting particle at the point of gamma decay
2. emission angle with respect to the emitting particle. 

Because high-purity Germanium detectors have intrinsic resolutions on the order of 0.1%,  the Doppler shift reconstruction will often require more corrections than a scintillation based detector to achieve the best possible resolution. This page will cover the basic steps required for a Doppler shift reconstruction following the steps in the paper mentioned above.

**A. Determining the optimal emission velocity** 
The first step is to choose the initial beta (velocity) for the Doppler shift reconstruction. One can start from the velocity assuming the gamma-ray is emitted at the center of the target (which can be determined using LISE). This will not be the final beta used for the reconstruction. Instead, we treat beta as a parameter, and one should look at a summary spectrum where the axes are energy vs. beta used in the reconstruction. It is likely that one will find a beta where the peaks line up considerably better than this initial guess at beta; ** however, it is important to note that if a beta is to be used for any other purpose (such as determining the safe scattering angle for a Coulomb excitation experiment or calculation a Coulomb excitation cross section, among other things), then the mid-target beta should be used **

**B.The "Phi" Correction**  
In this first step we assume in the Doppler reconstruction that the angle theta used in the reconstruction is aligned with the optical axis. The next step is to calculate the emission angle event-by-event with respect to the particle trajectory at the target location. (This is what Dirk refers to as the "phi" correction).

These first two corrections are the primary corrections that will need to be completed every time one does a Doppler reconstruction. For all following corrections, one should first look for the correlation to determine whether the correction is actually necessary before applying it blindly.

TO BE COMPLETED.