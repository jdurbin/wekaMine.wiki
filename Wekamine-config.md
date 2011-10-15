= wekaMineConfig =

== wekaMineExperiments ==
A wekaMine config file documents one or more experiments.  An experiment has the following fields:

* classifier  (e.g. SMO, etc.)
* attributeEvaluation (e.g. InformationGain)
* attributeSearch  (e.g. Ranker)
* numAttributes for attribute evaluator to return. 
* class Attribute (e.g. TIMEsurvival) 
* discretization (e.g. median, quartile, TedDichotomizer, etc.) 

Each of these fields can have a wide range of parameters and even include whole other algorithms.   For example, support vector machines have a variety of parameters, and also a variety of kernel algorithms to choose from.  Boosting classifiers are meta-classifiers, and specify whole other classifiers as one of their parameters.    The range of possible
combinations explodes very quickly.   In order to help keep this multi-dimensional search through algorithm space manageable, wekaMine implements a string substituion configuration file.  

== wekaMineConfigFile ==

This file has a few basic principles:

* Terms:  Any word followed by = [list] will expand to that list.  
* Keyword:  Any word beginning with a $ is a keyword and will attempt to be expanded from previously defined terms. 
* Range:   Any pair of braces is assumed to contain a start, stop, and increment to define a range of values, like:  {start,stop,increment}

=== Example ===

This is probably easiest to see with an example.   Consider a set of experiments where we look at TIMESurvival and PLATINUM_FREE_INTERVAL_MONTHS.  Say we want to 
look at SMO using the default kernel trying three different -C values.   Additionally, we want to try FisherLD and InformationGain as attribute selectors.   A config file for this might look like:

<pre>
expand{

    eval = ['durbin.weka.FisherLDEval','weka.attributeSelection.InfoGainAttributeEval']
    search = ['weka.attributeSelection.Ranker']

    classifier = ['weka.classifiers.functions.SMO -M -C {1,3,1} -L 0.0001 -P 1.0E-12 -N 0 -V -1 -W 1]

    classAttribute = [PLATINUM_FREE_INTERVAL_MONTHS,TIMESurvival]

    discretization = [median]

    experiments = [      
	'$atEval,$atSearch,$numAttributes,$classifier,$classAttr,$discretization'
    ]  
}
</pre>

This configuration file would produce the following list of experiments:

<pre>
durbin.weka.FisherLDEval,weka.attributeSelection.Ranker,weka.classifiers.functions.SMO -C 1 -L 0.0001 -P 1.0E-12 -N 0 -V -1 -W 1,200,PLATINUM_FREE_INTERVAL_MONTHS,median
durbin.weka.FisherLDEval,weka.attributeSelection.Ranker,weka.classifiers.functions.SMO -C 2 -L 0.0001 -P 1.0E-12 -N 0 -V -1 -W 1,200,PLATINUM_FREE_INTERVAL_MONTHS,median
durbin.weka.FisherLDEval,weka.attributeSelection.Ranker,weka.classifiers.functions.SMO -C 3 -L 0.0001 -P 1.0E-12 -N 0 -V -1 -W 1,200,PLATINUM_FREE_INTERVAL_MONTHS,median
durbin.weka.FisherLDEval,weka.attributeSelection.Ranker,weka.classifiers.functions.SMO -C 1 -L 0.0001 -P 1.0E-12 -N 0 -V -1 -W 1,200,TIMESurvival,median
durbin.weka.FisherLDEval,weka.attributeSelection.Ranker,weka.classifiers.functions.SMO -C 2 -L 0.0001 -P 1.0E-12 -N 0 -V -1 -W 1,200,TIMESurvival,median
durbin.weka.FisherLDEval,weka.attributeSelection.Ranker,weka.classifiers.functions.SMO -C 3 -L 0.0001 -P 1.0E-12 -N 0 -V -1 -W 1,200,TIMESurvival,median
weka.attributeSelection.InfoGainAttributeEval,weka.attributeSelection.Ranker,weka.classifiers.functions.SMO -C 1 -L 0.0001 -P 1.0E-12 -N 0 -V -1 -W 1,200,PLATINUM_FREE_INTERVAL_MONTHS,median
weka.attributeSelection.InfoGainAttributeEval,weka.attributeSelection.Ranker,weka.classifiers.functions.SMO -C 2 -L 0.0001 -P 1.0E-12 -N 0 -V -1 -W 1,200,PLATINUM_FREE_INTERVAL_MONTHS,median
weka.attributeSelection.InfoGainAttributeEval,weka.attributeSelection.Ranker,weka.classifiers.functions.SMO -C 3 -L 0.0001 -P 1.0E-12 -N 0 -V -1 -W 1,200,PLATINUM_FREE_INTERVAL_MONTHS,median
weka.attributeSelection.InfoGainAttributeEval,weka.attributeSelection.Ranker,weka.classifiers.functions.SMO -C 1 -L 0.0001 -P 1.0E-12 -N 0 -V -1 -W 1,200,TIMESurvival,median
weka.attributeSelection.InfoGainAttributeEval,weka.attributeSelection.Ranker,weka.classifiers.functions.SMO -C 2 -L 0.0001 -P 1.0E-12 -N 0 -V -1 -W 1,200,TIMESurvival,median
weka.attributeSelection.InfoGainAttributeEval,weka.attributeSelection.Ranker,weka.classifiers.functions.SMO -C 3 -L 0.0001 -P 1.0E-12 -N 0 -V -1 -W 1,200,TIMESurvival,median
</pre>

So in this case, our config file expanded to 12 experiments.

=== Special keywords ===

Specifying "none" as the classifier does attribute selection only.  
Specifying "none" as the discretization similarly performs no discretization.

One can give explicit discretization cutoffs, for example here are three different cutoffs to try:

discretization = ['5;10','4.5;5','4;12']

=== Parameters ===
Not all parameters vary with the experiment.  For parameters that are global, the wekaMine config file has a second section "params", which looks like:

<pre>
params{
  allowNegativeClass = false
  cvFolds = 5
  //prefilter ="BRAF1,<1"
}
</pre>

=== More Realistic Example ===

A more realistic example follows.  In this example we are trying a variety of SMO kernels, a variety of classifier algorithms, a variety of attribute selectors, several discretizations, over several class attributes.   This configuration file specifies over 300 separate experiments.  

<pre>
// An actual working configuration example..
// 
// time ./wekaMine/wekaMine -d ./data/vijver2002.tab -i ./data/vijver2002.clinical.tab -c ./cfg/vijver2002.cfg -m 200  -o ./results/vijver  
// 
// Expand section contains all the keyword and number range expansions that will generate a list of experiments.  That is, all 
// per-experiment variables will be documented in expand.  
expand{
    atSearch=['weka.attributeSelection.Ranker']  
    atEval=['weka.attributeSelection.GainRatioAttributeEval',
            'weka.attributeSelection.OneRAttributeEval -S 1 -F 10 -B 6',
            'weka.attributeSelection.InfoGainAttributeEval'            
    ]
      
    // Try 1st,2nd,3rd, and 4th degree polynomials kernels.  
    kernel = [
      'weka.classifiers.functions.supportVector.PolyKernel -C 250007 -E {1,4,1}'
    ]
    
    // Try SMO with C values from 1 to 3, and for each of those try all four kernels specified in the kernel section 
    // This means 4*3 = 12 experiments already.
    //  
    // Note the quotes around the kernel.  This classifier string will be passed, unmodified, to weka, so it needs to be 
    // exactly the kind of string weka expects.  Weka needs quotes around the -K parameter to isolate the kernel 
    // options, and so we have to put quotes in our classifier string here. 
    classifier = [
        'weka.classifiers.functions.SMO -M -C {1,3,1} -L 0.0001 -P 1.0E-12 -N 0 -V -1 -W 1 -K \"$kernel\"',
        'weka.classifiers.trees.J48 -C 0.25 -M 2',
        'weka.classifiers.trees.RandomForest -I 2 -K 0 -S 1',
        'weka.classifiers.misc.HyperPipes',
        'weka.classifiers.bayes.NaiveBayes'
    ]
    
    // Clinical attributes to try to predict.  Can list them individually, or use keyword 'ALL' 
    // to indicate to classify on ALL clinical parameters. 
    classAttr = [
	'TIMEsurvival',
	'TIMEmeta',
	'TIMErecurrence']
	
  
   // Different ways to discretize the class variable.  In this case it's all binary, but it could be 
   // some k-value discretization, or something continuous.  Last is a fixed cutoff split. 
   discretization = ['median','quartile','4.99;5.0']

    // Or, if no discretization is desired, you can specify none or nominal: 
    // none means treat numbers as numeric and non-numbers as nominal
    // nominal means treat everything as nominal (i.e. numbers are nominal codes)
    //discretization = ['nominal']
    
   // -1 says to let attribute eval choose number of attributes. 
   numAttributes = ['20','100','200','1000','-1'] 

    // An experiment specification is a string like:
    //
    // attributeSelection, attributeSelectionRanker,numAttributes, classifier, classAttribute , discretization
    // 
    // This will soon be replaced with a map  [classifier:$classifier, atEval:$atEval,numAttributes:-1,classAttr:$classAttr]
    // so that elements are keyed by name instead of fixed position and so that you can omit unused elements.  
    experiments = [
      '$atEval,$atSearch,$numAttributes,$classifier,$classAttr,$discretization'
    ]  
}

params{
	censoredAttribute = "EVENTdeath"
  cvFolds = 5
	// -1 seed means seed with time clock...
	cvSeed = -1
}
</pre>

=== Future improvements ===

Pretty soon I plan to make changes to the code to eliminate the need to put quotes around every list entry, since that's kind of a pain.  

There is also a fair chance that the params{} section will go away because I'd like the parameters to be per/experiment values too.  However, to keep the experiment spec from growing into an even longer list of obligatory terms, I'll probably replace the experiment line with key-value map so that you can include just the things you use and 
in any order.  Something like:

<pre>

 cvFolds = ['5','10']
 experiments = [
      classifier=$classifier
      classAttr=$classAttr
      discretization=$discretization
      cvFolds=$cvFolds
    ]  
</pre>

Or, perhaps even better, I will replace it with a linear sequence of steps, denoted by type, like:

<pre>

experiments= [
    filter: $normalization, 
    filter:$discretization,
    attrEval: $attributeEval,
    attrSearch: $attrSearch,
    attrSearch.numAttributes: $numAttributes,
    classifier: $classifier,
    classifier.classAttribute: $classAttribute]
</pre>

A filter would be a generic unsupervised transformation, so one could have an arbitrary number of these.   Or maybe a ufilter and a sfilter, where the latter would require a class attribute name.  In any case, something of that sort, where a series of pipeline steps is specified flexibly rather than hard-coded is in the future for wekaMine.
