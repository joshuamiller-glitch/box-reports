# NQ-SIDE READINGS TEST (EX-LON, 12 Dec 2026; the NQ readings available in the v6 week files: the 30 / 60-second price change and the seconds since the best price; tick-path resolution, second rows; NOT order-flow delta or large prints (not in the week files); KO-FIB, KO-RVWB, AS-PNF, AS-FADE pooled; target = never reaches 0.5 T; leave-one-week-out LightGBM AUC, 32 weeks)

t = 60 s: n = 1596 trades, never share 0.51
  time + progress + pullback (exc over stop, best so far, pullback, book, hour, side): AUC 0.700
  + 30 / 60-second price change (NQ delta readings): AUC 0.699
  + seconds since the best price: AUC 0.708
  + both: AUC 0.708
  by book KO-FIB (n 350): own-set vs +both: not fitted separately (pooled model; AUC computed on that book's rows): 
  by book KO-RVWB (n 385): own-set vs +both: not fitted separately (pooled model; AUC computed on that book's rows): 
  by book AS-PNF (n 283): own-set vs +both: not fitted separately (pooled model; AUC computed on that book's rows): 
  by book AS-FADE (n 578): own-set vs +both: not fitted separately (pooled model; AUC computed on that book's rows): 

t = 120 s: n = 1542 trades, never share 0.51
  time + progress + pullback (exc over stop, best so far, pullback, book, hour, side): AUC 0.736
  + 30 / 60-second price change (NQ delta readings): AUC 0.742
  + seconds since the best price: AUC 0.736
  + both: AUC 0.748
  by book KO-FIB (n 338): own-set vs +both: not fitted separately (pooled model; AUC computed on that book's rows): 
  by book KO-RVWB (n 381): own-set vs +both: not fitted separately (pooled model; AUC computed on that book's rows): 
  by book AS-PNF (n 274): own-set vs +both: not fitted separately (pooled model; AUC computed on that book's rows): 
  by book AS-FADE (n 549): own-set vs +both: not fitted separately (pooled model; AUC computed on that book's rows): 

t = 300 s: n = 1364 trades, never share 0.50
  time + progress + pullback (exc over stop, best so far, pullback, book, hour, side): AUC 0.786
  + 30 / 60-second price change (NQ delta readings): AUC 0.785
  + seconds since the best price: AUC 0.784
  + both: AUC 0.780
  by book KO-FIB (n 296): own-set vs +both: not fitted separately (pooled model; AUC computed on that book's rows): 
  by book KO-RVWB (n 352): own-set vs +both: not fitted separately (pooled model; AUC computed on that book's rows): 
  by book AS-PNF (n 250): own-set vs +both: not fitted separately (pooled model; AUC computed on that book's rows): 
  by book AS-FADE (n 466): own-set vs +both: not fitted separately (pooled model; AUC computed on that book's rows): 