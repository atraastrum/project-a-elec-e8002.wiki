# Gamry Electrochemical Toolkit

### Chronoamperometry
Chronoamperometry is a pulsed electrochemical technique used to acquire information about electrolyzed species.    

Our application needs to apply a constant potential to the working electrode.  Electrochem toolkit provides GAMRYCOMLib::IGamrySignalConst to create a constant signal. But when this interface is initialized an exception is thrown for an unknown reason. At the moment GAMRYCOMLib::IGamryStepConst is used to apply constant signal. In the literature on 
chronoamperometry the technique is based on step function.          

    
