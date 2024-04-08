The samplePDF classes are all related to containing information about a particular sample that you are trying to fit in your analysis. Practically this involves storing the number of events predicted in each analysis bin for each sample as well as modifying this for a given set of systematic and oscillation parameter values (i.e. "reweighting" the nominal Monte-Carlo prediction). Therefore, the samplePDF class also "talks" to a lot of other classes in MaCh3 especially the covariance and spline classes. In turn the FitterBase class then gets a poisson likelihood value from comparing the MC prediction and data in the samplePDF class.

Each experiment will need to create a samplePDF experiment class which inherits from a the samplePDFFDBase class in the core repository. This is intended as a guide to help you produce your own samplePDF class for your own experiment. This is intended to be as lightweight as possible and should mainly relate to the MC format that a particular experiment is using. You need to read this information into the data structures which the samplePDFFDBase class is expecting so that it can handle the "heavy lifting" such as the reweighting of the MC prediction.

**N.B.** - Currently (April 2024), experiment samplePDF classes should inherit from the samplePDFFDBase class in core (where FD stands for Far Detector). There is a samplePDFND (Near Detector) base class but this has not been tested for multiple experiments yet. In future releases of the core code (v2) we plan to have a single samplePDF class for both ND and FD to simplify this inheritance structure.

The samplePDFFDBase class is a virtual object and cannot be initialised on its own due to it having several pure virtual functions. It is these virtual functions which must be implemented in the experiment samplePDFFDBase class. Below is a list of the pure virtual functions that exist in the [samplePDFFDBase.h](https://github.com/mach3-software/MaCh3/blob/develop/samplePDF/samplePDFFDBase.h) file.

>   virtual void SetupWeightPointers() = 0;
>  // Calculate the norm weight for a given event
>  virtual double CalcXsecWeightFunc(int iSample, int iEvent) = 0;
>  virtual double ReturnKinematicParameter(std::string KinematicParamter, int iSample, int iEvent) = 0;
>  virtual double ReturnKinematicParameter(double KinematicVariable, int iSample, int iEvent) = 0;
>  virtual std::vector<double> ReturnKinematicParameterBinning(std::string KinematicParameter) = 0;