==Bimodality Index Filter==

<pre>durbin.weka.BimodalityIndexFilter</pre>

Computes an index of how apparently bimodal the distribution of values is for each attribute.  In particular, treats each attribute as a mixture of two Gaussians, uses clustering to find two sub-populations, estimates the parameters of the Gaussian for each sub-population,  and computes a bimodality index based on these parameters.   Removes attributes whose bimodality index falls below a given threshold.  The remaining attributes have their values replaced with the bimodality index (in that way, this unsupervised attribute selection also serves as a kind of normalization).  

== Exponential Normalization Filter ==
<pre>durbin.weka.ExponentialNormalizationFilter</pre>

Transforms the distribution of attribute values for each attribute into an exponentially distributed set of values.  

== FisherLDEval ==
<pre>durbin.weka.FisherLDEval</pre>

Supervised attribute evaluation.  Ranks attributes based on Fisher's Linear Discriminant. 

== NumericToQuartileNominal ==
<pre>durbin.weka.NumericToQuartileNominal</pre>
Attribute discretization.. converts numeric value into quartile split nominal value.  

== Balanced Random Forest ==

<pre>durbin.weka.BalancedRandomForest</pre>

A random forest constructed of random trees that are individually balanced.   Supposedly performs better on highly imbalanced data.   Balanced random trees can either be created by downsampling the majority class or re-sampling the minority class.
