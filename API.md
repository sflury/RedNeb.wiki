<!DOCTYPE html>

<html lang="en" data-content_root="./">
<body>
            
  <section id="module-redneb">
<span id="redneb-module"></span><h1>redneb module</h1>
<dl class="simple">
<dt>dependencies:</dt><dd><p>numpy 1.17.3
pyneb 1.1.10
scipy 1.4.1
pandas 1.2.1</p>
</dd>
<dt>note:</dt><dd><p>pandas dependency for dered_iter only</p>
</dd>
<dt>author:</dt><dd><p>Sophia Flury 2022.02.15</p>
</dd>
</dl>

<h3>balmer_red</h3>
<dl class="py function">
<dt class="sig sig-object py" id="redneb.balmer_red">
<span class="sig-prename descclassname"><span class="pre">redneb.</span></span><span class="sig-name descname"><span class="pre">balmer_red</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">waves</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">f_intr</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">ew</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">ebmv</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">star_abs</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">ext_law</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">'ccm89'</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">j</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">0</span></span></em><span class="sig-paren">)</span></dt>
<dd><p>Function to artificially redden intrinsic Balmer decrements and introduce
stellar absorption effects. Used by calc_ebmv_from_balmer to fit intrinsic
decrements obtained from temperatures and densities to observed decrements.</p>
<dl class="simple">
<dt>Model is</dt><dd><p>f_obs/f_obs,H-beta = f_intr/f_intr,Hbeta * (EW_obs + EW_abs)/(EW_obs) *                               (EW_obs,Hbeta)/(EW_obs,Hbeta + EW_abs) *                               10**( -0.4*E[B-V]*(k_H-k_Hbeta) )</p>
</dd>
</dl>
</dd></dl>

<h3>calc_ebmv_from_balmer</h3>
<dl class="py function">
<dt class="sig sig-object py" id="redneb.calc_ebmv_from_balmer">
<span class="sig-prename descclassname"><span class="pre">redneb.</span></span><span class="sig-name descname"><span class="pre">calc_ebmv_from_balmer</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">wave</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">flux</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">flux_err</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">None</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">temp</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">10000.0</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">dens</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">100.0</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">ext_law</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">'ccm89'</span></span></em><span class="sig-paren">)</span></dt>
<dd><dl>
<dt>Name</dt><dd><p>calc_ebmv_from_balmer</p>
</dd>
<dt>Purpose</dt><dd><p>Calculate E(B-V) for a desired extinction using Balmer line fluxes
alpha, beta, gamma, and delta.  Computes recombination coefficients
and extinction coefficients to populate a NxN matrix containing
E(B-V) values from all N available Balmer fluxes. Rows and columns
organized as below by the pair of lines used to compute E(B-V) where
the ith row is the numerator and the jth column is the denominator
(although this does not matter since the flux ratio cancels the sign).
Diagonal elements set to nan since a single line yields no
selective extinction. Example matrix if Ha, Hb, Hy, and Hd fluxes
provided to the script:</p>
<div class="highlight-default notranslate"><div class="highlight"><pre><span></span>   <span class="n">Ha</span>  <span class="n">Hb</span>  <span class="n">Hy</span>  <span class="n">Hd</span>
<span class="n">Ha</span> <span class="o">--</span>
<span class="n">Hb</span>     <span class="o">--</span>
<span class="n">Hy</span>         <span class="o">--</span>
<span class="n">Hd</span>             <span class="o">--</span>
</pre></div>
</div>
<p>Returns the upper diagonal elements of this matrix, ordered row by row.</p>
</dd>
<dt>Arguments</dt><dd><dl class="field-list simple">
<dt class="field-odd">wave (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>1xN array of the Balmer line wavelengths</p>
</dd>
<dt class="field-even">flux (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>1xN array of the Balmer line fluxes</p>
</dd>
</dl>
</dd>
<dt>Keyword Arguments</dt><dd><dl class="field-list simple">
<dt class="field-odd">tem (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>Balmer electron temperature in K. Default is 10^4 K.</p>
</dd>
<dt class="field-even">den (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>Balmer electron density in cm^-3. Default is 10^2 cm^-3.</p>
</dd>
<dt class="field-odd">ext_law (<em>str</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>String containing the name of the extinction law.
Currently supports ‘ccm89’, ‘calzetti’,’smc’, and
‘fitz99’. Default is ‘ccm89’.</p>
</dd>
</dl>
</dd>
<dt>Returns</dt><dd><dl class="field-list simple">
<dt class="field-odd">eBmV (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>a 1xC array of E(B-V) values derived from the
observed Balmer flux ratios using Case B recombination
coefficients and an assumed extinction law. When flux is not
reported or computed E(B-V) is negative, E(B-V) is set to zero.
C is given by the number of combinations of flux ratios without
duplicates such that C=1/2 N!/(N-2)! for n emission line fluxes.</p>
</dd>
</dl>
</dd>
</dl>
</dd></dl>

<h3>dered_iter</h3>
<dl class="py function">
<dt class="sig sig-object py" id="redneb.dered_iter">
<span class="sig-prename descclassname"><span class="pre">redneb.</span></span><span class="sig-name descname"><span class="pre">dered_iter</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">flux0</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">eqwd</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">ext_law</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">'ccm89'</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">abs_corr</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">False</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">verbose</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">True</span></span></em><span class="sig-paren">)</span></dt>
<dd><dl>
<dt>Name</dt><dd><p>dered_iter</p>
</dd>
<dt>Purpose</dt><dd><p>Compute E(B-V) from Balmer lines using the temperature and density computed
from the emission lines to determine the intrinsic Balmer decrement. Fluxes
are corrected for inferred, error-weighted E(B-V) value, temp and dens are
recomputed from corrected lines, and process is iteratively repeated until
converging on a consistent solution for E(B-V).</p>
</dd>
<dt>Arguments</dt><dd><dl class="field-list simple">
<dt class="field-odd">flux0 (<em>pd.DataFrame</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>single-row pandas dataframe with emission line
fluxes anderrors in columns labeled in PyNeb fashion:
ElemSpec_waveA and ElemSpec_waveAe. Recombination lines
require additional r after the species number. E.g., for
H-alpha, H1r_6563A for flux and H1r_6563Ae for error and
for [O III]5007, O3_5007A for flux and O3_5007Ae for
error. Fluxes are assumed to have been corrected for
MilkyWay extinction prior to passing to dered_iter.</p>
</dd>
<dt class="field-even">eqwd (<em>pd.DataFrame</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>single-row pandas dataframe with emission line
fluxes and errors in columns labeled as <cite>flux0</cite>.</p>
</dd>
</dl>
</dd>
<dt>Keyword Arguments</dt><dd><dl class="field-list">
<dt class="field-odd">ext_law (<em>str</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>string indicating the extinction law to use. Currently
supports ‘ccm89’, ‘calzetti’,’smc’, and
‘fitz99’. Default is ‘ccm89’.</p>
</dd>
<dt class="field-even">abs_corr (<em>bool</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>boolean indicating whether to include stellar absorption
correction in the E(B-V) estimate. If <cite>True</cite>, will use
scipy.optimize.curve_fit to fit the intrinsic ratios to
the observed ratios of Balmer fluxes assuming</p>
<blockquote>
<div><dl class="simple">
<dt>f_obs/f_obs,Hb = f_0/f_0,Hb*10^(-0.4*E[B-V]*(k-k_Hb))</dt><dd><p>(ew+ew_abs)/ew*ew_Hb/(ew_Hb+ew_abs)</p>
</dd>
</dl>
</div></blockquote>
<p>If <cite>False</cite>, will calculate the E(B-V) for all possible
Balmer flux ratio permutations assuming</p>
<blockquote>
<div><p>f_obs1/f_obs2 = f_0,1/f_0,2*10^(-0.4*E[B-V]*(k_1-k_2))</p>
</div></blockquote>
<p>and take the error-weighted average to be the
characteristic extinction.
Default is <cite>False</cite>.</p>
</dd>
<dt class="field-odd">verbose (<em>bool</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>boolean indicating whether to print used Balmer lines,
observed fluxes (normalized to H-beta), corrected fluxes
(normalized to H-beta), and characteristic E(B-V) and
stellar absorption correction.</p>
</dd>
</dl>
</dd>
<dt>Returns</dt><dd><dl class="field-list simple">
<dt class="field-odd">ebmv (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>variance-weighted E(B-V) estimated from Balmer lines</p>
</dd>
<dt class="field-even">ebmv (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>error in E(B-V). If <cite>abs_corr=True</cite>, this is computed from
the covariance matrix of the best-fit parameters. If
<cite>abs_corr=False</cite> (default), this is computed from the
variance weights used to compute the characteristic
E(B-V).</p>
</dd>
<dt class="field-odd">star_abs (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>if <cite>abs_corr=True</cite>, the error-weighted stellar
absorption correction; if <cite>abs_corr=False</cite>, zero.</p>
</dd>
<dt class="field-even">star_abs (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>if <cite>abs_corr=True</cite>, the error in the stellar
absorption correction computed from the covariance
matrix of best-fit parameters; if <cite>abs_corr=False</cite>,
zero.</p>
</dd>
</dl>
</dd>
</dl>
</dd></dl>

<h3>fit_ebmv_starabs</h3>
<dl class="py function">
<dt class="sig sig-object py" id="redneb.fit_ebmv_starabs">
<span class="sig-prename descclassname"><span class="pre">redneb.</span></span><span class="sig-name descname"><span class="pre">fit_ebmv_starabs</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">wave</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">flux</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">ew</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">flux_err</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">None</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">ebmv_guess</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">None</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">temp</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">10000.0</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">dens</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">100.0</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">ext_law</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">'ccm89'</span></span></em><span class="sig-paren">)</span></dt>
<dd><dl class="simple">
<dt>Name</dt><dd><p>fit_ebmv_starabs</p>
</dd>
<dt>Purpose</dt><dd><p>Calculate E(B-V) and stellar absorption correction for a desired extinction
law using provided Balmer line fluxes.  Computes recombination coefficients
using PyNeb and extinction coefficients using the assumed extinction law.
Uses scipy.optimize.curve_fit implementation of Levenberg-Marquardt to
fit intrinsic emissivities to observed fluxes with E(B-V) and stellar
absorption lines as free parameters.</p>
</dd>
<dt>Arguments</dt><dd><dl class="field-list simple">
<dt class="field-odd">flux (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>1xn array of the Balmer line fluxes ordered by
decreasing wavelength as floats, starting with H alpha
(3-&gt;2, w=6563 Ang), proceeding to H beta (4-&gt;2, w=4861 Ang),
H gamma (5-&gt;2, w=4340 Ang), etc. Substitute zeros for
undetected lines. Supports up to H eta (9-&gt;2, w=3835 Ang).</p>
</dd>
<dt class="field-even">ew (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>1xn array of the Balmer line equivalent widths ordered
in the same manner as <cite>flux</cite>.</p>
</dd>
</dl>
</dd>
<dt>Keyword Arguments</dt><dd><dl class="field-list simple">
<dt class="field-odd">ebv_guess (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>Best guess for E(B-V). Default is None.</p>
</dd>
<dt class="field-even">tem (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>Balmer electron temperature in K. Default is 10^4 K.</p>
</dd>
<dt class="field-odd">den (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>Balmer electron density in cm^-3. Default is 10^2 cm^-3.</p>
</dd>
<dt class="field-even">ext_law (<em>str</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>String containing the name of the extinction law.
Currently supports ‘ccm89’, ‘calzetti’,’smc’, and
‘fitz99’. Default is ‘ccm89’.</p>
</dd>
</dl>
</dd>
<dt>Returns</dt><dd><dl class="field-list simple">
<dt class="field-odd">eBmV (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>best-fit E(B-V), accounting for uncertainty in Balmer
lines and equivalent widths</p>
</dd>
<dt class="field-even">star_abs (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>best-fit stellar absorption in Ang, accounting for
uncertainty in Balmer lines and equivalent widths</p>
</dd>
<dt class="field-odd">eBmV_err (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>uncertainty in best-fit E(B-V)</p>
</dd>
<dt class="field-even">star_abs_err (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>uncertainty in best-fit stellar absorption</p>
</dd>
</dl>
</dd>
</dl>
</dd></dl>

<h3>fit_starabs</h3>
<dl class="py function">
<dt class="sig sig-object py" id="redneb.fit_starabs">
<span class="sig-prename descclassname"><span class="pre">redneb.</span></span><span class="sig-name descname"><span class="pre">fit_starabs</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">wave</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">flux</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">ew</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">ebmv</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">0.0</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">flux_err</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">None</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">temp</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">10000.0</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">dens</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">100.0</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">ext_law</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">'ccm89'</span></span></em><span class="sig-paren">)</span></dt>
<dd><dl class="simple">
<dt>Name</dt><dd><p>fit_starabs</p>
</dd>
<dt>Purpose</dt><dd><p>Calculate stellar absorption correction for a desired extinction law and
known/assumed E(B-V) using provided Balmer line fluxes and equivalent
widths.  Computes recombination coefficients using PyNeb and extinction
coefficients using the assumed extinction law.Uses scipy.optimize.curve_fit
implementation of Levenberg-Marquardt to fit intrinsic emissivities to
observed fluxes with stellar absorption lines as the free parameter.</p>
</dd>
<dt>Arguments</dt><dd><dl class="field-list simple">
<dt class="field-odd">flux (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>1xn array of the Balmer line fluxes ordered by
decreasing wavelength as floats, starting with H alpha
(3-&gt;2, w=6563 Ang), proceeding to H beta (4-&gt;2, w=4861 Ang),
H gamma (5-&gt;2, w=4340 Ang), etc. Substitute zeros for
undetected lines. Supports up to H eta (9-&gt;2, w=3835 Ang).</p>
</dd>
<dt class="field-even">ew (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>1xn array of the Balmer line equivalent widths ordered
in the same manner as <cite>flux</cite>.</p>
</dd>
</dl>
</dd>
<dt>Keyword Arguments</dt><dd><dl class="field-list simple">
<dt class="field-odd">ebmv (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>Assumed E(B-V). Default is 0.0.</p>
</dd>
<dt class="field-even">tem (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>Balmer electron temperature in K. Default is 10^4 K.</p>
</dd>
<dt class="field-odd">den (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>Balmer electron density in cm^-3. Default is 10^2 cm^-3.</p>
</dd>
<dt class="field-even">ext_law (<em>str</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>String containing the name of the extinction law.
Currently supports ‘ccm89’, ‘calzetti’,’smc’, and
‘fitz99’. Default is ‘ccm89’.</p>
</dd>
</dl>
</dd>
<dt>Returns</dt><dd><dl class="field-list simple">
<dt class="field-odd">star_abs (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>best-fit stellar absorption in Ang, accounting for
uncertainty in Balmer lines and equivalent widths</p>
</dd>
<dt class="field-even">star_abs_err (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>uncertainty in best-fit stellar absorption</p>
</dd>
</dl>
</dd>
</dl>
</dd></dl>

<h3>get_ext_coeff</h3>
<dl class="py function">
<dt class="sig sig-object py" id="redneb.get_ext_coeff">
<span class="sig-prename descclassname"><span class="pre">redneb.</span></span><span class="sig-name descname"><span class="pre">get_ext_coeff</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">wave</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">ext_law</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">'ccm89'</span></span></em><span class="sig-paren">)</span></dt>
<dd><dl class="simple">
<dt>Purpose</dt><dd><p>Obtain extinction coefficients for desired extinction law
at given wavelengths.</p>
</dd>
<dt>Arguments</dt><dd><dl class="field-list simple">
<dt class="field-odd">wave (<em>float</em> or <em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>wavelength(s) in Ang at which to evaluate
the extinction law</p>
</dd>
</dl>
</dd>
<dt>Keyword Arguments</dt><dd><dl class="field-list simple">
<dt class="field-odd">ext_law (<em>str</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>Extinction law to evaluate. Currently
supports ‘ccm89’, ‘calzetti’,’smc’, and
‘fitz99’. Default is ‘ccm89’.</p>
</dd>
</dl>
</dd>
<dt>Returns</dt><dd><p>Extinction coefficient(s) A_lambda / E(B-V) evaluated at the given
wavelength(s) for the desired extinction law</p>
</dd>
</dl>
</dd></dl>

<h3>red_corr</h3>
<dl class="py function">
<dt class="sig sig-object py" id="redneb.red_corr">
<span class="sig-prename descclassname"><span class="pre">redneb.</span></span><span class="sig-name descname"><span class="pre">red_corr</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">wave</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">flux</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">eBmV</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">ext_law</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">'ccm89'</span></span></em><span class="sig-paren">)</span></dt>
<dd><dl class="simple">
<dt>Purpose</dt><dd><p>Apply reddening correction to given fluxes at given wavelengths
for a value of E(B-V) and desired extinction law.</p>
</dd>
<dt>Arguments</dt><dd><dl class="field-list simple">
<dt class="field-odd">wave (<em>float</em> or <em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>wavelength(s) in Ang at which to evaluate
the extinction law</p>
</dd>
<dt class="field-even">flux (<em>float</em> or <em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>fluxes corresponding to wave which to
correct for reddening</p>
</dd>
<dt class="field-odd">eBmV (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>E(B-V) value to scale extinction coefficients for reddening
correction</p>
</dd>
</dl>
</dd>
<dt>Keyword Arguments</dt><dd><dl class="field-list simple">
<dt class="field-odd">ext_law (<em>str</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>Extinction law to evaluate. Currently
supports ‘ccm89’, ‘calzetti’,’smc’, and
‘fitz99’. Default is ‘ccm89’.</p>
</dd>
</dl>
</dd>
<dt>Returns</dt><dd><p>Reddening-corrected fluxes for the assumed extinction law scaled by given
E(B-V).</p>
</dd>
</dl>
</dd></dl>

</section>

  </body>
</html>