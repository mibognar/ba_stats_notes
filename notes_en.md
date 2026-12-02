<!-- English translation of notes.md. Keep section and widget markers. See README.md. -->

<!-- section: s1 -->

## 1. Scientific thinking and the role of statistics

Psychology is an empirical science: it aims to understand human behaviour,
cognition, and emotions through systematic observations and measurements.

Psychological phenomena are complex, and human behaviour varies considerably
across people and situations. Even a real psychological effect may not be
observable in every individual or in every measurement.

::: note
**The purpose of statistics:**

To summarise observed data, estimate population characteristics, and test
scientific hypotheses while taking uncertainty into account.
:::

For example, a researcher might investigate whether sleep deprivation impairs
memory performance. Even if the mean is indeed lower after sleep deprivation,
**they must examine how large the difference is, how variable the data are,
and how compatible the result is with random sampling variation.**

### 1.1. Population and sample

**Population:** the entire set of individuals or observations about which
we want to draw conclusions.

**Sample:** the subset of the population from which we actually collect data.

| Population parameter | Sample statistic |
| --- | --- |
| Expected value (population mean): \(\mu\) | Sample mean: \(\bar{x}\) |
| Standard deviation: \(\sigma\) | Standard deviation: \(s\) |
| Size of a finite population: \(N\) | Sample size: \(n\) |

Population parameters are usually unknown. We estimate them using statistics
calculated from a sample. However, a sample provides only uncertain information
about the entire population.

### 1.2. Descriptive and inferential statistics

**Descriptive statistics:** describing the data actually observed, using measures
such as the mean, standard deviation, and frequencies.

**Inferential statistics (statistical inference):** drawing conclusions about
a population from a sample while taking sampling uncertainty into account.

Descriptive statistics asks:
*What are the observed data like?*

Inferential statistics asks:
*What can the data tell us about the population?*

<!-- section: s2 -->

## 2. Descriptive statistics

In descriptive statistics, **measures of central tendency** describe the centre
of the data, **measures of dispersion** describe variability, and
**measures of shape** describe the shape of the distribution.

### 2.1. Measures of central tendency

#### Mean (arithmetic mean)

The mean is the sum of the observations divided by their number.

::: formula
\[
\bar{x}=\frac{1}{n}\sum_{i=1}^{n}x_i
\]
:::

::: example
**Example:**

2, 4, 4, 6, 9.

\[
\bar{x}=\frac{2+4+4+6+9}{5}=5
\]
:::

The mean takes every observation into account but is sensitive to extreme values.

#### Median

The middle value when the data are arranged in order of magnitude.
In this example, the median is 4. With an even number of observations,
we take the mean of the two middle values. The median is less sensitive
to extreme values.

#### Mode

The most frequently occurring value. Here it is 4.
A distribution may have more than one mode.

### 2.2. Measures of dispersion

Measures of dispersion describe how much observations differ from one another.
Two distributions may have the same mean while differing considerably in dispersion.

{{widget:dispersionChart}}

#### Range

The difference between the largest and smallest values.

::: formula
\[
R=x_{\max}-x_{\min}
\]
:::

In the example, \(9-2=7\). It is easy to calculate but sensitive to extreme observations.

#### Variance

A measure of variability calculated from the squared deviations of observations
from their mean.

::: formula
\[
s^2=\frac{\sum_{i=1}^{n}(x_i-\bar{x})^2}{n-1}
\]
:::

The measure used here, with denominator \(n-1\), is the
**corrected sample variance**, also called the unbiased sample variance.
For independent, identically distributed observations with finite variance,
it is an unbiased estimator of the population variance; it has \(n-1\) degrees of freedom.
The version with denominator \(n\) is the uncorrected sample variance.
Both measure variance. Keep track of the denominator and what the measure is
intended to estimate.

#### Standard deviation (SD)

::: formula
\[
s=\sqrt{\frac{\sum_{i=1}^{n}(x_i-\bar{x})^2}{n-1}}
\]
:::

The standard deviation is the square root of the variance.
It is expressed in the original units of measurement.
The precise name of \(s\) here is the **corrected sample standard deviation**;
throughout the rest of these notes, we call it the sample standard deviation for short.

#### Interquartile range (IQR)

::: formula
\[
IQR=Q_3-Q_1
\]
:::

The difference between the third and first quartiles.
It describes the spread of the middle 50% of the data
and is less sensitive to outliers.

### 2.3. Measures of shape: skewness and kurtosis

#### Skewness (asymmetry)

**Skewness** describes the asymmetry of a distribution.
It is a **measure of shape** that complements measures of dispersion;
it is quantified using a skewness coefficient.

- **Positive (right) skewness:** the right tail is longer, extending towards large values.
- **Negative (left) skewness:** the left tail is longer, extending towards small values.
- **Zero skewness:** characteristic of symmetric distributions, but does not by itself establish symmetry or normality.

::: example
**Example:** Reaction times are often right-skewed: many responses are relatively
fast, but a few are very slow. On an easy test, many high scores and a few low
scores may produce a left-skewed distribution.
:::

#### Kurtosis

**Kurtosis** is a measure of distribution shape. The **Kurtosis** value in JASP's
descriptive statistics table is the sample-size-adjusted **excess kurtosis**.
We denote it by \(K\). Its theoretical reference value for the normal distribution is 0.


### 2.4. Which measure should we choose?

| Data characteristic | Recommended measure |
| --- | --- |
| Approximately symmetric distribution | Mean and standard deviation |
| Strongly skewed distribution | Median and IQR |
| Categorical variable | Frequency, percentage |
| Describing extreme values | Minimum, maximum, range |

<!-- section: s3 -->

## 3. Probability and random variation

Probability expresses how likely an event is within a given probability model.

- \(P=0\): the probability of the event is zero.
- \(P=0.5\): a probability of 50%.
- \(P=1\): the event occurs with probability 1.

In finite models with equally likely outcomes, 0 corresponds to an impossible
event and 1 to a certain event. In a continuous distribution, the probability
of a particular value may be 0 without that value being impossible.

For a finite set of equally likely elementary outcomes, classical probability is:

\[
P=\frac{\text{number of favourable outcomes}}{\text{total number of outcomes}}
\]

When a fair coin is tossed, the probability of heads is \(0.5\).
However, ten tosses do not necessarily produce exactly five heads.

This is **random variation**: observed results may differ from expected values
even when the underlying probability remains unchanged.

### 3.1. Random variation in psychology

Reaction times, memory scores, and other psychological measurements vary
between participants and across repeated measurements.

Suppose two populations have the same mean reaction time.
Two randomly selected samples may nevertheless have means of 510 and 520 ms.

::: note
**Important:**

A difference between sample means does not automatically establish a difference
between population means. Inferential statistics addresses this uncertainty.
:::

<!-- section: s4 -->

## 4. The normal distribution and z-scores

### 4.1. The normal distribution

The normal distribution is a symmetric, bell-shaped continuous probability distribution.

Its two parameters are the mean (\(\mu\)), which determines its centre,
and the standard deviation (\(\sigma\)), which determines its width.

{{widget:normalChart}}

For a normal distribution, approximately:

- 68% of values fall within 1 standard deviation of the mean.
- 95% of values fall within 2 standard deviations of the mean.
- 99.7% of values fall within 3 standard deviations of the mean.

Not every psychological variable is normally distributed.
For example, reaction times are often right-skewed.

### 4.2. z-scores

A z-score expresses how many population standard deviations an observation
lies from the mean.

::: formula
\[
z=\frac{x-\mu}{\sigma}
\]
:::

A positive z-score indicates an observation above the mean;
a negative score indicates one below it.

::: example
**Example:**

An intelligence test has a mean of 100 and a standard deviation of 15.
A person scores 130.

\[
z=\frac{130-100}{15}=2
\]

The score is two standard deviations above the mean.
In a normal distribution, approximately 97.7% of values lie below this point.
:::

<!-- section: s5 -->

## 5. Sampling distributions and standard error

### 5.1. What is a sampling distribution?

Suppose the population mean intelligence score is 100.

We randomly select 30 people and calculate their mean.
It might be 103. A second sample might yield 98, and a third 101.

Repeating this thousands of times, always with the same sample size,
and plotting the sample means illustrates **the sampling distribution of the sample mean**.
The theoretical sampling distribution describes the possible values of the sample
mean and their associated probabilities.

::: note
The distribution of observations describes variability between individuals.
The sampling distribution of the sample mean shows how sample means would vary
across repeated samples.
:::

Illustrating the sampling distribution with a [repeated-sampling simulation](https://www.esci-dances.thenewstatistics.com/).

### 5.2. Standard error (SE)

The standard deviation of a statistic's sampling distribution is called its standard error.

For independent, identically distributed observations, the standard error of the mean is:

::: formula
\[
SE_{\bar{x}}=\frac{\sigma}{\sqrt{n}}
\]
:::

Because the population standard deviation is usually unknown,
we estimate the standard error using the sample standard deviation:

::: formula
\[
\widehat{SE}_{\bar{x}}=\frac{s}{\sqrt{n}}
\]
:::

At a fixed sample size, a larger standard deviation produces a larger standard error;
at a fixed standard deviation, a larger sample size produces a smaller standard error.

::: example
**Example:**

The anxiety scores of 100 students have a standard deviation of 20.

\[
\widehat{SE}_{\bar{x}}=\frac{20}{\sqrt{100}}=2
\]

For 400 students, with the same standard deviation:

\[
\widehat{SE}_{\bar{x}}=\frac{20}{\sqrt{400}}=1
\]
:::

{{widget:standard-error}}

### 5.3. The central limit theorem

For independent, identically distributed observations with finite, positive variance,
the sampling distribution of the sample mean can be approximated by a normal
distribution in a large sample, even when the population is not normally distributed.
More precisely, the distribution of the standardised sample mean converges to the
standard normal distribution.

This does not mean that the data themselves become normally distributed.
The theorem concerns the distribution of sample means.

There is no universal sample size, such as \(n=30\), that guarantees an adequate
normal approximation for every population. The sample size needed depends on
distribution shape; strong skewness and extreme values may require a larger sample.

<!-- section: s6 -->

## 6. Scientific hypotheses and NHST

**NHST** stands for *null hypothesis significance testing*.

### 6.1. Scientific and statistical hypotheses

A scientific hypothesis is an explanation or prediction about a phenomenon.

For example: *Sleep deprivation impairs memory performance.*

To investigate this statistically, we formulate hypotheses about population parameters.

#### Null hypothesis (\(H_0\))

Usually states that the population difference or effect under investigation is zero.

::: formula
\[
H_0:\mu_1=\mu_2
\]
:::

#### Alternative hypothesis (\(H_1\))

The competing statement that the population parameter differs
from the value specified by the null hypothesis.

::: formula
\[
H_1:\mu_1\neq\mu_2
\]
:::

### 6.2. One-sided and two-sided hypotheses

**Two-sided hypothesis:** a difference may occur in either direction.

::: formula
\[
H_1:\mu_1\neq\mu_2
\]
:::

**One-sided hypothesis:** the researcher investigates a difference
in a direction specified in advance.

::: formula
\[
H_1:\mu_1<\mu_2
\]
:::

The direction must be chosen and justified before examining the results.
A two-sided test is generally the default.

### 6.3. The steps of NHST

1. Formulate the \(H_0\) and \(H_1\) hypotheses.
2. Choose the significance level (\(\alpha\)) in advance.
3. Calculate the test statistic and p-value.
4. Compare the p-value with \(\alpha\).
5. Reject or do not reject the null hypothesis.

::: note
If \(p\leq\alpha\), reject \(H_0\).<br>

If \(p>\alpha\), do not reject \(H_0\).<br>

NHST does not directly calculate the probability that \(H_0\) or \(H_1\) is true.
:::

<!-- section: s7 -->

## 7. Test statistics, z-values, and t-values

### 7.1. Test statistic

A **test statistic** is a quantity calculated from a sample to test a statistical
hypothesis. In z-tests and t-tests, the difference between an estimate and its
null-hypothesis value is divided by its standard error. The expression below
applies to these standardised differences, not to every test statistic.
Pearson's r, for example, is not itself such a standard-error ratio.

::: formula
\[
\text{Test statistic}
=
\frac{\text{Observed estimate}-\text{Hypothesised value}}
{\text{Standard error}}
\]
:::

A 10-point difference is more extreme with a standard error of 2 points
than with a standard error of 20 points.

### 7.2. z-test statistic (u-test)

With a known population standard deviation and a normally distributed population,
we can use a z-test to investigate the expected value.
Hungarian teaching materials often call this a **u-test**.
In large samples, it can also be used as an approximate procedure under appropriate conditions.

::: formula
\[
z=\frac{\bar{x}-\mu_0}{\sigma/\sqrt{n}}
\]
:::

A z-test statistic of 2 means that the sample mean is two standard errors
above the mean specified by the null hypothesis.

This is not the same as an individual z-score: for that score, the denominator
is the population standard deviation; here, it is the standard error of the sample mean.

### 7.3. t-test statistic

In psychological research, the population standard deviation is usually unknown,
so we estimate it from the sample.

::: formula
\[
t=\frac{\bar{x}-\mu_0}{s/\sqrt{n}}
\]
:::

The t-value indicates how many estimated standard errors the observed mean
differs from the mean assumed under the null hypothesis.

### 7.4. The t-distribution

The t-distribution resembles the standard normal distribution but has more
probability mass in its tails (heavier tails): values that are large in absolute
magnitude occur more often. This reflects the additional uncertainty arising
from estimating the population standard deviation.

The shape of the t-distribution depends on its degrees of freedom (\(df\)).
For a one-sample t-test:

::: formula
\[
df=n-1
\]
:::

As the degrees of freedom increase, the t-distribution approaches
the standard normal distribution.

::: note
To determine the p-value, we need the degrees of freedom and whether the test
is one-sided or two-sided, as well as the t-value.
:::

<!-- section: s8 -->

## 8. The p-value and statistical significance

### 8.1. Definition of the p-value

The **p-value** is the probability, assuming that the null hypothesis
and the statistical model are correct, of obtaining a test statistic equal to
or more extreme than the observed value, in the direction or directions
specified by the test.

How likely is a result at least this extreme if the null hypothesis and the
model assumptions hold?

A small p-value means that the observed result would be relatively unusual
under the null model, which includes both the null hypothesis and the test assumptions.

### 8.2. What does the p-value not mean?

- \(p=0.03\) does not mean that the probability of the null hypothesis being true is 3%.
- It does not mean that the probability of the alternative hypothesis being true is 97%.
- It does not mean that there is a 3% probability that the result occurred purely by chance.
- It does not indicate the size or practical importance of the effect.

### 8.3. Significance level

The significance level (\(\alpha\)) is a decision threshold specified in advance.
A common choice is \(\alpha=0.05\).

| p-value | Decision at \(\alpha=0.05\) |
| --- | --- |
| 0.003 | Reject \(H_0\) |
| 0.041 | Reject \(H_0\) |
| 0.049 | Reject \(H_0\) |
| 0.051 | Do not reject \(H_0\) |
| 0.300 | Do not reject \(H_0\) |

The 0.05 threshold is a convention. Results with \(p=0.049\) and \(p=0.051\)
are substantively similar, even though the threshold leads to different decisions.

### 8.4. Decisions about the alternative hypothesis

If the p-value is sufficiently small, we reject the null hypothesis
in favour of the specified alternative hypothesis.

If \(p>\alpha\), we do not reject the null hypothesis.
This **does not mean accepting or proving \(H_0\)**.

A non-significant result may reflect a genuinely zero effect,
but it may also result from an insufficient sample size or high measurement variability.

### 8.5. Type I and Type II errors

| Decision | \(H_0\) is true | \(H_0\) is false |
| --- | --- | --- |
| Reject \(H_0\) | Type I error | Correct rejection |
| Do not reject \(H_0\) | Correct decision | Type II error |

**Type I error:** rejecting a true null hypothesis.
For a properly calibrated test, its probability is controlled by \(\alpha\).

**Type II error:** failing to reject a false null hypothesis.
Its probability is denoted by \(\beta\).

**The power of a test**, also called **statistical power**:

::: formula
\[
\text{Power}=1-\beta
\]
:::

The power of a test is the probability of rejecting the null hypothesis
when a specified true effect exists.

A larger sample, lower variability, and a larger true effect generally increase
statistical power.

<!-- section: s9 -->

## 9. The three basic t-tests

The independent-samples t-test is also called the **independent two-sample t-test**.
The paired-samples t-test is also called the **paired t-test** or **dependent-samples t-test**.

All three t-tests compare a mean difference with its estimated standard error.

| Test | Research question | Data structure |
| --- | --- | --- |
| One-sample | Does a mean differ from a reference value? | One sample |
| Independent-samples | Do two population means differ? | Two independent groups |
| Paired-samples | Does the mean within-pair difference differ from zero? | Related measurements |

### 9.1. One-sample t-test

We compare a population mean with a specified reference value.

::: example
**Example:**

A memory test has a reference mean of 100 points.
A sample of 25 people has a mean of 106 and a standard deviation of 12.

\[
H_0:\mu=100
\]

\[
H_1:\mu\neq100
\]

::: formula
\[
t=\frac{106-100}{12/\sqrt{25}}=2.50
\]
:::

\[
df=25-1=24
\]

**Result:**

\(t(24)=2.50,\quad p\approx0.020\).
:::

Because \(p<0.05\), we reject \(H_0\).
We found statistically significant evidence that the population mean differs from 100.

### 9.2. Independent-samples t-test

We compare the population means of two independent groups.

::: example
**Example:**

The attentional performance of a mindfulness-training group and a control group.

|  | Training | Control |
| --- | --- | --- |
| \(n\) | 25 | 25 |
| Mean | 80 | 70 |
| SD | 15 | 15 |

\[
H_0:\mu_1-\mu_2=0
\]

\[
H_1:\mu_1-\mu_2\neq0
\]
:::

Student's independent-samples t-test uses a pooled standard deviation:

::: formula
\[
s_p=
\sqrt{
\frac{(n_1-1)s_1^2+(n_2-1)s_2^2}
{n_1+n_2-2}
}
\]
:::

::: formula
\[
t=
\frac{\bar{x}_1-\bar{x}_2}
{s_p\sqrt{\frac{1}{n_1}+\frac{1}{n_2}}}
\]
:::

In the example, the pooled standard deviation is 15,
and the standard error of the difference is approximately 4.24.

::: formula
\[
t=
\frac{80-70}
{15\sqrt{\frac{1}{25}+\frac{1}{25}}}
\approx2.36
\]
:::

The degrees of freedom are:

::: formula
\[
df=n_1+n_2-2=48
\]
:::

**Result:**
\(t(48)=2.36,\quad p\approx0.022\).

We reject \(H_0\). There is a significant difference between
the groups' mean attentional performance.

A significant difference alone does not establish causation.
The research design must also be taken into account.

#### Student's and Welch's t-tests

Student's version assumes equal population variances (**homogeneity of variance**).
Welch's version does not require this assumption and is therefore often
a preferable default choice.

::: formula
\[
t_{\mathrm{Welch}}=
\frac{\bar{x}_1-\bar{x}_2}
{\sqrt{\frac{s_1^2}{n_1}+\frac{s_2^2}{n_2}}}
\]
:::

Welch's test uses adjusted degrees of freedom.

### 9.3. Paired-samples t-test

We compare related observations, such as the same individuals' scores
before and after an intervention.

::: example
**Example:**

We measure the anxiety of 16 participants before and after an intervention.

We define the difference scores as:

\[
d_i=x_{i,\text{before}}-x_{i,\text{after}}
\]

Mean difference: 4 points.<br>
Standard deviation of the difference scores: 6 points.

\[
H_0:\mu_d=0
\]

\[
H_1:\mu_d\neq0
\]

::: formula
\[
t=\frac{\bar{d}}{s_d/\sqrt{n}}
=\frac{4}{6/\sqrt{16}}
\approx2.67
\]
:::

\[
df=16-1=15
\]

**Result:**

\(t(15)=2.67,\quad p\approx0.018\).
:::

We reject \(H_0\). The mean difference between the measurements
before and after the intervention is statistically significant.

::: note
**An important connection:**

Mathematically, a paired-samples t-test is a one-sample t-test
performed on the pairs' difference scores.
:::

<!-- section: s10 -->

## 10. Assumptions of t-tests

The validity of t-tests depends on whether the statistical model's assumptions hold.

| Test | Important assumptions |
| --- | --- |
| One-sample | Independent observations; a normally distributed population for exact small-sample inference. |
| Independent-samples | Independent observations; within-group normality for small-sample inference; Student's version also requires homogeneity of variance. Welch's degrees of freedom are determined using an approximation. |
| Paired-samples | Independent pairs; meaningful pairing; normally distributed difference scores for exact small-sample inference. |

The tests may be sensitive to extreme outliers, particularly in small samples.

For the paired-samples t-test, the normality assumption concerns the difference
scores, not necessarily the raw measurements.

t-tests are often robust to moderate violations of normality,
but strong skewness, outliers, and dependent observations may threaten their validity.

### 10.1. When normality is violated: the Mann–Whitney test

When comparing two **independent groups**, if normality is substantially violated,
particularly in a small sample, the **Mann–Whitney U test** may be considered
instead of the independent-samples t-test. This is a nonparametric, rank-based
procedure that does not assume normality. It does, however, require independent
observations and at least an ordinal level of measurement.

The test ranks the two groups' values together. It does not directly test
differences between means. For distributions with the same shape that differ
only by a location shift, it can also be interpreted in terms of a difference
between medians. With different distribution shapes, a significant result
does not necessarily indicate a difference between medians.

::: note
The Mann–Whitney test applies to **independent samples**, so it does not replace
the paired-samples t-test. For related measurements, another procedure,
such as the Wilcoxon signed-rank test under appropriate conditions, may be suitable.
A minor violation of normality does not automatically require replacing the t-test;
sample size, outliers, and the research question must also be considered.
:::

<!-- section: s11 -->

## 11. Effect sizes and confidence intervals

The Hungarian terms **hatásméret** and **hatásnagyság** both mean **effect size**.
**Konfidenciaintervallum** and **megbízhatósági intervallum** both mean **confidence interval**.

Statistical significance is not the same as the size or practical importance of an effect.

In a large sample, even a very small effect may be statistically significant.
In a small sample, a practically important effect may fail to reach statistical significance.

### 11.1. Cohen's d

Cohen's d expresses a difference in standard deviation units.

One-sample test:

::: formula
\[
d=\frac{\bar{x}-\mu_0}{s}
\]
:::

Independent samples, using the pooled standard deviation:

::: formula
\[
d=\frac{\bar{x}_1-\bar{x}_2}{s_p}
\]
:::

One common measure for paired samples:

::: formula
\[
d_z=\frac{\bar{d}}{s_d}
\]
:::

| Absolute value of Cohen's d | Conventional interpretation |
| --- | --- |
| 0.20 | Small effect |
| 0.50 | Medium effect |
| 0.80 | Large effect |

These are only rough guidelines, not universal cut-offs.
The sign of the measure indicates the direction of the comparison.

### 11.2. Confidence interval

A confidence interval is an interval estimate of a population parameter.

A 95% t-based confidence interval for a mean:

::: formula
\[
CI_{95\%}=
\bar{x}\pm t_{0.975,df}\,
\widehat{SE}_{\bar{x}}
\]
:::

::: example
**Example:**

Mean = 106, SE = 2.4, \(df=24\), critical \(t\approx2.064\).

\[
106\pm2.064\times2.4
\]

\[
CI_{95\%}=[101.05;\ 110.95]
\]
:::

The interval does not contain the null-hypothesis value of 100,
which is consistent with the two-sided t-test being significant at the 0.05 level.

::: note
A 95% confidence interval is calculated using a procedure that, under appropriate
conditions, contains the true population parameter in 95% of repeated samples.
It does not mean that the particular, fixed parameter has a 95% probability
of falling inside the given interval.
:::

<!-- section: s12 -->

## 12. Which t-test should we choose?

{{widget:test-selector}}

<!-- section: s13 -->

## 13. Reporting statistical results

In psychology, statistical results are reported in APA style.

Reporting a t-test usually involves the means, standard deviations, t-value,
degrees of freedom, p-value, and, where possible, the effect size and confidence interval.

::: example
**Significant result:**

<br>

An independent-samples t-test showed that the training group
(\(M=80,\ SD=15\)) scored significantly higher than the control group
(\(M=70,\ SD=15\)), \(t(48)=2.36,\ p=0.022,\ d=0.67\).
:::

::: example
**Non-significant result:**

<br>

The difference in memory performance between the two groups was not significant,
\(t(48)=1.12,\ p=0.268\).
:::

A non-significant result does not establish the absence of a difference.
Interpretation should also take the uncertainty of the estimate and
the psychological importance of the effect into account.

<!-- section: s14 -->

## 14. Summary of key concepts

| Concept | Definition |
| --- | --- |
| Mean | The arithmetic mean of the observations. |
| Median | The middle value of the ordered data. With an even number of observations, take the mean of the two middle values. |
| Mode | The most frequently occurring value. |
| Variance | A measure of dispersion based on squared deviations from the mean. Uncorrected sample variance divides their sum by n; corrected sample variance divides it by n−1. |
| Standard deviation | The square root of variance, expressing dispersion in the original units. It is not the simple average of absolute deviations. |
| Interquartile range (IQR) | The difference between the upper and lower quartiles, \(Q_3-Q_1\). |
| Skewness | A measure of distribution asymmetry. |
| Kurtosis | A measure of distribution shape. JASP reports corrected excess kurtosis, with a reference value of 0 for the normal distribution. |
| Probability | A number from 0 to 1 assigned to an event within a model. The favourable-to-total outcome count applies to finite, equally likely elementary outcomes. |
| Normal distribution | A symmetric, bell-shaped distribution. |
| z-score | Deviation from the mean in standard deviation units. |
| Sampling distribution | The distribution of a statistic across repeated samples. |
| Standard error | The standard deviation of a statistic's sampling distribution. |
| \(H_0\) | The null hypothesis under investigation. |
| \(H_1\) | The alternative hypothesis. |
| t-value | The difference between the estimated and hypothesised values, standardised by its standard error. |
| t-distribution | The reference distribution for t-tests. |
| Degrees of freedom | Information available after accounting for estimates and constraints; n−1 in the one-sample t-test, for example. |
| p-value | The probability of obtaining a test statistic at least as extreme as the observed value, assuming the null hypothesis and model assumptions hold. |
| Significance level | The upper bound fixed in advance for the probability of a Type I error (\(\alpha\)); the decision threshold compared with the p-value. |
| Type I error | Rejecting a true \(H_0\). |
| Type II error | Failing to reject a false \(H_0\). |
| Power of a test (statistical power) | The probability of rejecting \(H_0\) for a specified effect size, sample size, and \(\alpha\); \(1-\beta\). |
| Effect size | A numerical description of the magnitude of a difference or association; it may be in original units or standardised. |
| Confidence interval | An interval estimate calculated by a procedure with a specified long-run coverage. The 95% refers to the procedure, not the probability of a fixed parameter. |
| Covariance | Describes how deviations of two variables from their means vary together; depends on measurement units. |
| Correlation coefficient | Pearson's r is covariance standardised by the two standard deviations, ranging from −1 to +1. |
| Outcome (dependent variable) | The variable whose values or distribution the model describes. |
| Predictor | A variable used to describe or predict an outcome. |
| Intercept | The model's expected Y when numerical predictors are zero and factors take the reference values implied by their coding. |
| Slope | The estimated change in mean Y per unit difference in X; with interactions it can depend on other predictor values. |
| Regression coefficient | An estimated or population parameter of a regression model. |
| Residual | The observed value minus its fitted value: \(e_i=y_i-\hat{y}_i\). |
| Error term | The unobserved deviation from the conditional expectation in the population model. |
| R-squared | The proportion of sample outcome variation accounted for by an ordinary least-squares model with an intercept. |
| Homogeneity of variances | Equal population variances across the groups or cells being studied. |
| Homoscedasticity | Constant conditional error variance in regression. |
| Heteroscedasticity | Nonconstant conditional error variance. |
| Multicollinearity | Strong linear relationships among predictors that make individual coefficient estimation difficult. |
| Factor and level | A categorical explanatory variable and one of its categories. |
| Main effect | A factor difference averaged over other factors using specified weights. |
| Interaction | A difference or slope associated with one predictor depends on another predictor. |
| Sphericity | Equal variances of difference scores for all pairs of within-subject conditions. |
| Fixed effect | A parameter describing a population-average relationship in a mixed model. |
| Random effect | A model component describing differences between people or groups. |
| Random intercept | A person's or group's deviation from the population reference level. |
| Random slope | A person's or group's deviation from the population-average slope. |

<!-- section: s15 -->

## 15. Practice questions

Answer the questions, then click “Check answers”.

{{widget:quiz}}

{{widget:gradeBtn}}

{{widget:resetBtn}}

{{widget:quizScore}}

<!-- section: s16 -->

## 16. Pearson correlation

### 16.1. Before correlation: covariance

**Covariance** describes how two variables' deviations from their means vary
together. For each person, subtract the mean of X from their X-value and the
mean of Y from their Y-value, then multiply the two deviations.

- If both values are above their own means, or both are below, the product is positive.
- If one value is above its own mean and the other below, the product is negative.
- Summing the products across all pairs shows which pattern dominates.

The corrected sample covariance, for at least two pairs, is:

::: formula
\[
s_{XY}=\frac{1}{n-1}\sum_{i=1}^{n}(x_i-\bar{x})(y_i-\bar{y})
\]
:::

Positive covariance indicates a positive linear association; negative covariance
indicates a negative one. Zero covariance indicates no linear association,
but a curved relationship may still exist.

::: example
**Simple calculation:** Three people study for 1, 2, and 3 hours and score
50, 60, and 70. The means are 2 hours and 60 points.
The deviation products are \((-1)(-10)=10\), \(0\cdot0=0\), and \(1\cdot10=10\).
Thus \(s_{XY}=(10+0+10)/(3-1)=10\) hour·points.
:::

The magnitude of covariance depends on measurement units: converting hours
to minutes multiplies it by 60, even though the relationship is no stronger.
Therefore, comparing covariance magnitudes alone is not a useful way to compare
the strength of associations between different pairs of variables.

### 16.2. From covariance to Pearson correlation

The **Pearson correlation coefficient**, \(r\), describes the **direction and
strength of the linear association** between two numerical variables.
Each person contributes a matched pair of values. For example:
are students' weekly working hours associated with their stress scores?

Divide covariance by the product of the two corrected sample standard deviations
to remove dependence on measurement units:

::: formula
\[
r=\frac{s_{XY}}{s_Xs_Y}
\]
:::

In the calculation above, \(s_X=1\) hour and \(s_Y=10\) points, so
\(r=10/(1\cdot10)=1\): the three illustrative pairs lie on a straight line.
Both variables must have a standard deviation greater than zero.
Substituting the formulas for covariance and the standard deviations gives:

::: formula
\[
r=\frac{\sum_{i=1}^{n}(x_i-\bar{x})(y_i-\bar{y})}
{\sqrt{\sum_{i=1}^{n}(x_i-\bar{x})^2\sum_{i=1}^{n}(y_i-\bar{y})^2}}
\]
:::

| Value | Interpretation |
| --- | --- |
| \(r>0\) | Larger X-values tend to accompany larger Y-values. |
| \(r<0\) | Larger X-values tend to accompany smaller Y-values. |
| \(r=0\) | No linear association; a curved relationship may still exist. |
| \(r=-1\) or \(r=1\) | A perfect negative or positive linear association. |

The coefficient is a unitless number between −1 and +1.
Its absolute value indicates strength. Judge practical importance in relation
to values typical of the research field and the reliability of the measurements.

::: example
**Illustrative example:** Sleep duration and stress have a correlation of \(r=-0.40\).
People who sleep more tend to have lower stress scores. This does not mean
that an hour of sleep reduces stress by 0.40 points: correlation is not
a slope, and it does not establish causation.
:::

Normality is not needed to calculate r. However, the classical model for
the usual small-sample parametric inference assumes a **joint, bivariate normal
distribution** for the two variables.

### 16.4. Practical workflow and reporting

1. Make a scatterplot and check the data, relationship shape, and independence.
2. Calculate r, its confidence interval, and the p-value for \(H_0:\rho=0\), where \(\rho\) is the population correlation.
3. Report the number of pairs, r, the interval, the p-value, and a substantive interpretation. Address multiple testing when testing many correlations.

Methods background: [Pearson correlation](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.pearsonr.html), [Spearman correlation](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.spearmanr.html).

<!-- section: s17 -->

## 17. Simple linear regression

### 17.1. Research question and model

We describe the expected value of a numerical **outcome (dependent variable)**, Y,
using one **predictor (independent variable)**, X. For example, how are weekly
working hours associated with stress scores? Calling a variable “explanatory”
does not automatically imply a causal explanation. The term “independent
variable” does not imply that predictors are statistically independent of one another.

::: formula
\[
Y_i=\beta_0+\beta_1X_i+\varepsilon_i,
\qquad \hat{y}_i=b_0+b_1x_i,
\qquad e_i=y_i-\hat{y}_i
\]
:::

\(\beta_0\) is the population intercept, \(\beta_1\) the slope, and
\(\varepsilon_i\) the error term. The b's are coefficients estimated from the sample.
\(e_i\) is a **residual**: the observed value minus the fitted value.
Ordinary least squares minimises the sum of squared residuals.

::: example
**Illustrative model:** \(\hat{y}=12+1.8x\), where x is weekly working hours.
At five hours, the predicted stress score is 21. One additional working hour
is associated with a predicted score that is 1.8 points higher on average.
The value 12 is the prediction at X = 0; interpret it substantively only
if zero is meaningful in the setting studied.
:::

### 17.2. Assumptions, checks, and responses

| Assumption or diagnostic issue | Check and possible response |
| --- | --- |
| Constant error variance: homoscedasticity. | A funnel-shaped residual plot suggests heteroscedasticity. Consider robust standard errors or a justified variance model. |
| Approximately normal errors for the usual small-sample tests and intervals. | Examine a residual Q–Q plot. With major departures, check model shape and outliers and consider appropriate robust inference. |
| No observations that determine the result almost single-handedly. | Examine cases with unusual predictor values (high leverage) and cases that strongly influence the estimates, for example using Cook's distance. Document the sensitivity of the results. |

The normality assumption concerns model errors, not X or the entire Y distribution.
Robust standard errors do not correct an inappropriate model shape or biased sampling.

### 17.3. Reading the results

The sign and size of \(b_1\), its confidence interval, and the test of
\(H_0:\beta_1=0\) matter more than the p-value alone.
**R-squared**, \(R^2\), is the proportion of sample variation in Y accounted for
by the model in an ordinary least-squares fit with an intercept.
It is not causal explanatory power. With one predictor and an intercept, \(R^2=r^2\).

Background: [least-squares regression](https://www.itl.nist.gov/div898/handbook/pmd/section1/pmd141.htm), [fit and residuals](https://www.itl.nist.gov/div898/handbook/pmd/section4/pmd44.htm).

<!-- section: s18 -->

## 18. Multiple linear regression

### 18.1. Several explanatory variables in one model

We use several predictors for one numerical Y. For example, we describe stress
scores using working hours, sleep duration, and social support.
This is still a model of a single outcome; it is not the same as a multivariate
procedure analysing several outcomes jointly.

::: formula
\[
Y_i=\beta_0+\beta_1X_{1i}+\beta_2X_{2i}+\cdots+\beta_pX_{pi}+\varepsilon_i
\]
:::

Each b coefficient indicates the predicted difference in Y associated with
a one-unit difference in its X, **holding the other predictors in the model constant**.
This is statistical adjustment, not proof of a causal effect.

::: example
**Illustrative estimate:** The coefficient for working hours is 1.2.
At the same sleep duration and social support, one additional weekly working hour
is associated with a predicted stress score 1.2 points higher.
This may differ from the association between working hours and stress considered alone.
:::

Categorical predictors are also possible: for a three-category variable,
we might use two **indicator variables** alongside an intercept and choose
a reference category. Category codes do not automatically form a meaningful numerical scale.

### 18.2. Assumptions and violations

The simple-regression checks concerning model shape, errors, and influential
cases still apply, but relationships must be examined after adjusting for
the other predictors.

| Additional issue | Meaning and possible response |
| --- | --- |
| Strong multicollinearity. | Highly related predictors can produce unstable b's and wide intervals. Examine the variance inflation factor (VIF) and the meaning of the variables; do not delete variables mechanically using a single cut-off. |
| Too many parameters and overfitting. | A model may learn sample noise. Choose theoretically justified predictors and use a separate test set or suitable cross-validation for prediction. |
| Omitted variables and unjustified controls. | “Controlling for everything” does not guarantee unbiased results. Let the research question and causal assumptions guide model specification. |

An \(X_1X_2\) product term can model an **interaction**: the association of one X
with Y may depend on the other X. Include the corresponding lower-order terms
as well; a coefficient is then not an average slope applicable in every situation.

<!-- section: s19 -->

## 19. One-way analysis of variance (ANOVA)

### 19.1. Comparing means

We compare the mean of a numerical outcome across the **levels** of one categorical
**factor**, usually in at least three independent groups. For example:
do exam scores differ across three study methods?
It can also be used with two groups; in the equal-variance case, the F-test
is equivalent to the two-sided independent-samples t-test.

::: formula
\[
H_0:\mu_1=\mu_2=\cdots=\mu_k,
\qquad F=\frac{MS_{\mathrm{between}}}{MS_{\mathrm{within}}}
\]
:::

MS is a sum of squares divided by its associated degrees of freedom.
For the classical test, \(df_1=k-1\) and \(df_2=N-k\).
F compares between-group differences with within-group variation.
A significant result indicates that **not all population means are equal**;
it does not identify which groups differ.

::: example
**Illustrative means:** independent study 62, small-group study 70,
individual tutoring 74 points. These numbers alone cannot establish significance:
sample sizes and within-group variability also matter.
:::

### 19.2. Assumptions and violations

| Issue | Practical check and possible response |
| --- | --- |
| Independent observations. | Each person belongs to one independent group. Repeated or classroom-clustered data require another model. |
| Approximately normal errors within groups. | Examine group-specific plots and a residual Q–Q plot. The distribution of Y pooled across groups need not be normal. |
| Homogeneity of variance in classical ANOVA. | Examine group standard deviations, residuals, and Levene's test. With unequal variances, consider Welch's ANOVA. |
| No dominant outliers. | Check the data; strong skewness or outliers may call for robust methods or a justified transformation. |

The procedure often tolerates modest non-normality with balanced group sizes.
This does not remove the need for checks. For ordinal data or major distributional
departures, the **Kruskal–Wallis test** may be an alternative, but it tests ranks,
not equality of means in general; interpreting it as a median comparison requires
additional assumptions about distribution shape.

### 19.3. Follow-up comparisons and reporting

Plan follow-up tests that address the research question. Many uncorrected
pairwise t-tests increase the risk of Type I errors. Use the Bonferroni correction.

Report F, both degrees of freedom, p, and an effect size such as eta squared
(\(\eta^2\)).
For follow-ups, include mean differences, intervals, and adjusted p-values.
A large F or small p is not itself the magnitude of the effect.

::: formula
\[
\eta^2=\frac{SS_{\mathrm{between}}}{SS_{\mathrm{total}}}
\]
:::

SS means sum of squares. Here \(\eta^2\) is the share of total sample
variation attributable to group differences, not a causal proportion.

Background: [NIST — model and assumptions](https://www.itl.nist.gov/div898/handbook/prc/section4/prc432.htm), [Welch's test and the ANOVA table](https://support.minitab.com/en-us/minitab/help-and-how-to/statistical-modeling/anova/how-to/one-way-anova/interpret-the-results/all-statistics-and-graphs/analysis-of-variance-table/).

<!-- section: s20 -->

## 20. Factorial ANOVA

### 20.1. Main effects and interactions

We examine the associations of two or more categorical factors with one numerical
outcome. We first consider a **between-subjects** design: each person belongs
to just one combination of factor levels, called a **cell**.
A 2 × 2 study has two factors, each with two levels, giving four cells.

Example: training type (control or active training) and exam workload
(low or high) in relation to performance.
A **main effect** describes differences between the levels of one factor,
averaging over the other factor's levels according to the chosen weighting.
An **interaction** means that the difference associated with one factor
depends on the level of the other.

::: example
**Illustrative cell means:**

| Condition | Low workload | High workload |
| --- | --- | --- |
| Control | 50 | 60 |
| Active training | 65 | 67 |

The training difference is 15 points at low workload and 7 at high workload.
The difference in differences is 7 − 15 = −8.
This suggests an interaction pattern, but statistical uncertainty must be assessed separately.
:::

For two binary factors coded 0/1, the regression form is:

::: formula
\[
Y_i=\beta_0+\beta_A A_i+\beta_B B_i+\beta_{AB}A_iB_i+\varepsilon_i
\]
:::

The \(A_iB_i\) term represents the interaction. Here \(\beta_A\) is the difference
at the B = 0 reference condition, not automatically the main effect averaged
over B. Coefficient meanings depend on coding.

### 20.2. Assumptions and violations

- **Independence:** do not analyse repeated measurements as independent cell observations. Use repeated-measures or mixed models instead.
- **Normality:** examine model errors or within-cell distributions, not the pooled Y distribution.
- **Homogeneity of variance:** the classical model assumes a common error variance across cells. With violations, consider a suitable heteroscedastic linear model or robust inference.
- **Cell sizes and estimability:** empty or very small cells can make some comparisons impossible or imprecise. With unequal cell sizes, specify contrasts, weighting, and the type of sums of squares especially carefully.

Separate Kruskal–Wallis tests for each factor do not replace an interaction test.
An appropriate alternative must address the full research design and the hypothesis.

### 20.3. Interpretation and reporting

Plot cell means with uncertainty intervals. With interactions, present
**simple effects**: differences for one factor at specified levels of the other,
with suitable multiplicity adjustments. A significant difference in one group
and a non-significant difference in another do not by themselves establish an interaction.

Report the F-tests, degrees of freedom, p-values,
and effect sizes for main effects and interactions, for example partial
\(\eta_p^2\). Interpret main effects alongside conditional differences when
interactions are present: an averaged difference can conceal an important pattern.

Partial \(\eta_p^2=SS_{\mathrm{effect}}/(SS_{\mathrm{effect}}+SS_{\mathrm{error}})\)
uses the sums of squares for the effect and its associated error.
It is not the proportion of total variance explained and is not always
directly comparable across different designs.

Background: [CMU — two-way ANOVA](https://www.stat.cmu.edu/~hseltman/309/Book/chapter11.pdf), [Oslo — factors and cells](https://www.nhm.uio.no/english/research/resources/past/help/twowayanova.html).

<!-- section: s21 -->

## 21. Repeated-measures ANOVA

### 21.1. The same people in several conditions

**Repeated-measures ANOVA** compares a numerical outcome measured in the same
people at several times or under several conditions. For example:
does anxiety change before training, immediately after training, and one month later?
Time is a three-level within-subject factor.

Scores from the same person may be related. This method accounts for that;
ANOVA treating every score as independent is inappropriate.
The null hypothesis here states that the three population time-point means are equal.

::: example
**Illustrative means:** before training 24, after training 19, follow-up 20 points.
This downward pattern does not establish which time points differ reliably.
Without a control group, change over time alone does not establish that training caused it.
:::

### 21.2. Assumptions and violations

| Issue | Meaning and practical response |
| --- | --- |
| Independent people and correct matching. | Independence between people is required; within-person dependence is allowed. Check identifiers and time points. |
| An appropriate error model and approximately normal relevant residuals or differences. | Examine individual trajectories, residuals, and outlying changes. Testing the pooled raw scores for normality is insufficient. |
| Sphericity with at least three within-subject levels. | The variances of difference scores for every pair of time points are equal. Mauchly's test and the estimated epsilon help assess this. |
| Handling missing measurements. | The conventional procedure often uses only people with complete records. Examine dropout patterns; a mixed model may be more suitable, but it also has missingness assumptions. |

With a sphericity violation, apply a correction such as **Greenhouse–Geisser**:
adjust the degrees of freedom and interpret the corrected p-value.

<!-- section: s22 -->

## 22. Linear mixed-effects models

### 22.1. When do we need them?

A **linear mixed-effects model** (linear mixed model, LMM) analyses a numerical
outcome when observations are not all independent. Examples include repeated
anxiety measurements within people or pupils within classrooms.
Many measurements do not represent the same number of independent people.

**Fixed effects** describe average associations in the population of interest.
**Random effects** model differences between people or groups.
The term random effect does not mean random assignment to groups.

### 22.2. Random intercepts and slopes

::: formula
\[
Y_{ij}=\beta_0+\beta_1t_{ij}+u_{0j}+u_{1j}t_{ij}+\varepsilon_{ij}
\]
:::

Here j denotes a person, i a measurement, and t time.
\(\beta_1\) is the average time slope. The **random intercept** \(u_{0j}\)
is the person's deviation from the population-average level at the reference time t = 0;
the **random slope** \(u_{1j}\) is their deviation from the average change.
A simpler random-intercept-only model omits the \(u_{1j}\) term.

::: example
**Illustrative interpretation:** The estimated fixed time coefficient is −0.6 points/week.
According to the model, the score is 0.6 points lower per week on average,
while starting levels and, in an appropriate model, slopes can differ between people.
Without a control group, this is still not an isolated training effect.
:::

<!-- section: takeaways -->

## Key takeaways

1. Sample statistics are not the same as population parameters.
2. Standard deviation describes variability in observations; standard error describes variability in an estimator.
3. The t-value compares an observed difference with its estimated standard error.
4. The p-value is not the probability that the null hypothesis is true.
5. A non-significant result does not prove the null hypothesis.
6. The choice of t-test is determined by the research design.
7. A full interpretation requires considering the effect size, uncertainty, and research design.

<!-- Editable quiz data: correct is a zero-based answer index. -->

```quiz
[
  {
    "q": "In a study, the sample mean is 75 and the standard deviation is 10. What does the standard deviation describe?",
    "opts": [
      "The precision of the estimate of the population mean.",
      "The variability of individual observations around the sample mean.",
      "The probability that the null hypothesis is true."
    ],
    "correct": 1,
    "explanation": "Standard deviation describes variability in individual observations. Standard error describes the sampling variability of an estimator."
  },
  {
    "q": "A sample has SD = 12 and n = 36. What is the estimated standard error of the sample mean?",
    "opts": ["12", "6", "2", "0.33"],
    "correct": 2,
    "explanation": "SE = 12 / √36 = 12 / 6 = 2."
  },
  {
    "q": "A statistical test gives p = 0.03. Which interpretation is correct?",
    "opts": [
      "The probability that the null hypothesis is true is 3%.",
      "Under the null hypothesis and the model, the probability of a result at least this extreme is 3%.",
      "The probability that the alternative hypothesis is true is 97%."
    ],
    "correct": 1,
    "explanation": "The p-value is the probability of a test statistic equal to or more extreme than the observed value, assuming the null hypothesis and the model, not the probability that the hypothesis is true."
  },
  {
    "q": "The same participants are measured before and after sleep deprivation. Which test should we use?",
    "opts": ["Independent-samples t-test", "One-sample z-test", "Paired-samples t-test"],
    "correct": 2,
    "explanation": "The measurements are related within individuals, so we use a paired-samples t-test."
  },
  {
    "q": "A two-sided t-test gives p = 0.18 at α = 0.05. What is the correct decision?",
    "opts": [
      "Accept the null hypothesis as true.",
      "Reject the null hypothesis.",
      "Do not reject the null hypothesis."
    ],
    "correct": 2,
    "explanation": "A non-significant result does not prove the null hypothesis. It only means that we do not reject it at the chosen level."
  },
  {
    "q": "If the standard deviation stays the same, how does increasing the sample size affect the standard error?",
    "opts": [
      "It increases the standard error.",
      "It decreases the standard error.",
      "It has no effect."
    ],
    "correct": 1,
    "explanation": "SE = s / √n. A larger n produces a smaller standard error."
  }
]
```

```explanations
{
  "one": "<strong>One-sample t-test.</strong> We compare the sample mean with a specified reference value. Each participant provides one observation.",
  "ind": "<strong>Independent-samples t-test.</strong> The two groups contain different participants, and we compare their population means.",
  "pair": "<strong>Paired-samples t-test.</strong> Each participant is measured twice. The test examines the mean of the within-person differences."
}
```
