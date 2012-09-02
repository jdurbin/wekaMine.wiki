<pre>
// An actual working configuration example..  Many variations are commented out to make it a short running example.  
//
expand{
    atSearch=['weka.attributeSelection.Ranker']  
    atEval=['weka.attributeSelection.GainRatioAttributeEval'
        //            'weka.attributeSelection.ChiSquaredAttributeEval',
        //            'weka.attributeSelection.SymmetricalUncertAttributeEval',
        //            'weka.attributeSelection.LatentSemanticAnalysis -R 0.95 -A 20',
        //            'weka.attributeSelection.OneRAttributeEval -S 1 -F 10 -B 6',
        //            'weka.attributeSelection.ReliefFAttributeEval -M -1 -D 1 -K 10',
        //            'weka.attributeSelection.InfoGainAttributeEval'            
]
      
    // Try 1st,2nd,3rd, and 4th degree polynomials kernels.  
    kernel = [
      'weka.classifiers.functions.supportVector.PolyKernel -C 250007 -E 2'
      // 'weka.classifiers.functions.supportVector.PolyKernel -C 250007 -E {1,4,1}',
    ]
    
    // Try SMO with C values from 1 to 4, and for each of those try all four kernels specified in the kernel section 
    // This means 4*4 = 16 expreiments already.
    //  
    // Note the quotes around the kernel.  This classifier string will be passed, unmodified, to weka, so it needs to be 
    // exactly the kind of string weka expects.  Weka needs quotes around the -K parameter to isolate the kernel 
    // options, and so we have to put quotes in our classifier string here. 
    classifier = [
		 'weka.classifiers.functions.SMO -C 1 -L 0.0001 -P 1.0E-12 -N 0 -V -1 -W 1 -K \"$kernel\"'
     //'weka.classifiers.trees.J48 -C 0.25 -M 2',
     // 'weka.classifiers.trees.RandomForest -I 2 -K 0 -S 1',
     // 'weka.classifiers.misc.HyperPipes',
     // 'weka.classifiers.bayes.NaiveBayes'
    ]
    
    // 9 attr selections
    // 6 algorithms
    // 4 kernels
    
    classAttr = ['TIMEsurvival']

    discretization = ['median']
		
    //numAttributes = ['50','100','200','500','1000','9000']
     numAttributes = ['200']
    
    // An experiment spec is a string like:
    //
    // classifier, attributeSelection, attributeSelectionRanker,numAttributes, classAttribute
    // 
    // So we have 16 SMO experiments + 2 other classifiers = 18 experiments * 3 feature cutoffs = 54 experiments.
    experiments = [
      '$classifier,$atEval,$atSearch,$numAttributes,$classAttr,$discretization'
    ]  
}

params{
  allowNegativeClass = false
  cvFolds = 5
  cvSeed = 1
}
</pre>