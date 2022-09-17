```
Timer unit: 1e-06 s

Total time: 87.8492 s
File: matcher.py
Function: _pair_up at line 214

Line #      Hits         Time  Per Hit   % Time  Line Contents
==============================================================
   214                                           @profile
   215                                           def _pair_up(
   216                                               sn: SolutionNumbers,
   217                                               idx: np.ndarray,
   218                                               notwo: np.ndarray,
   219                                               best_cost: np.ndarray,
   220                                               availabilities: np.ndarray | None = None,
   221                                               *,
   222                                               rng: np.random.Generator | None = None,
   223                                           ) -> PairUpResult | None:
   224                                               """Single trial of pairing up people.
   225
   226                                               Args:
   227                                                   sn: SolutionNumbers, specifying the number of groups of each size
   228                                                   idx:
   229                                                   notwo: Boolean array: Who vetoes to be in a group of only two-people
   230                                                   best_cost: Minimal objective function so far
   231                                                   availabilities: Boolean array of n_people x n_timeslots
   232                                                   rng: Random number generator
   233
   234                                               Returns:
   235                                                   None if we abort early because the current solution is worse than the best
   236                                               """
   237    195512     304540.0      1.6      0.3      assert sn.n_people == len(idx) == len(notwo)
   238    195512     880022.0      4.5      1.0      mask = np.full_like(idx, True)
   239    195512     101423.0      0.5      0.1      segmentation = []
   240    195512     385325.0      2.0      0.4      removed_idxs, _ = sample(mask, n=sn.removed, rng=rng)
   241    195512     221953.0      1.1      0.3      removed = set(idx[removed_idxs])
   242    195512     152978.0      0.8      0.2      mask[removed_idxs] = False
   243    195512     881664.0      4.5      1.0      cost = np.zeros_like(best_cost)
   244    195512     150828.0      0.8      0.2      cost[0] += sn.removed
   245    392195     222780.0      0.6      0.3      for i in range(3):
   246    392181     203857.0      0.5      0.2          group_size = i + 2
   247    392181     207003.0      0.5      0.2          n_groups = sn.partitions[i]
   248
   249    830693     494811.0      0.6      0.6          for _ in range(n_groups):
   250    634010     528036.0      0.8      0.6              this_mask = mask.copy()
   251    634010     330875.0      0.5      0.4              if group_size == 2:
   252                                                           this_mask[notwo] = False
   253   1268020   77295513.0     61.0     88.0              new_group_idx, n_joint_availabilities = sample(
   254    634010     317438.0      0.5      0.4                  this_mask, availabilities=availabilities, n=group_size, rng=rng
   255                                                       )
   256    633850     545633.0      0.9      0.6              mask[new_group_idx] = False
   257    633850     915566.0      1.4      1.0              segmentation.append(set(idx[new_group_idx]))
   258    633850     496513.0      0.8      0.6              cost[n_joint_availabilities] += 1
   259    633850    3104352.0      4.9      3.5              if lexicographic_greater(cost, best_cost):
   260                                                           # Abort early
   261    195338     106591.0      0.5      0.1                  return None
   262
   263        14         28.0      2.0      0.0      assert mask.sum() == 0
   264        14        169.0     12.1      0.0      assert removed | set.union(*segmentation) == set(idx)
   265
   266        14          8.0      0.6      0.0      joint_availabilities: None | np.ndarray = None
   267        14          9.0      0.6      0.0      if availabilities is not None:
   268        28         77.0      2.8      0.0          joint_availabilities = np.array(
   269        14       1075.0     76.8      0.0              [np.all(availabilities[list(group)], axis=0) for group in segmentation]
   270                                                   )
   271
   272        28         91.0      3.2      0.0      return PairUpResult(
   273        14          9.0      0.6      0.0          segmentation, removed, joint_availabilities=joint_availabilities, cost=cost
   274                                               )
```

```
Timer unit: 1e-06 s

Total time: 85.64 s
File: matcher.py
Function: sample at line 105

Line #      Hits         Time  Per Hit   % Time  Line Contents
==============================================================
   105                                           @profile
   106                                           def sample(
   107                                               mask: np.ndarray,
   108                                               n: int,
   109                                               availabilities: np.ndarray | None = None,
   110                                               *,
   111                                               rng: np.random.Generator | None = None,
   112                                               max_joint_av_boon=5,
   113                                               wasted_resource_offset=3,
   114                                           ) -> tuple[np.ndarray, int]:
   115                                               """Put people in a group of fixed size in a way that helps to maximize the number
   116                                               of joint availabilities of each group in the ent.
   117
   118                                               Args:
   119                                                   mask:
   120                                                   n: Sample/group size
   121                                                   availabilities:
   122                                                   rng:
   123                                                   max_joint_av_boon: This limits the probability boost for joint availabilities.
   124                                                   wasted_resource_offset: The lower this parameter, the more we punish people with
   125                                                       many availabilities being assigned to a group where the joint availability
   126                                                       does not "profit from it"
   127
   128                                               Returns:
   129                                                   Set of indices of people belonging into group, joint availabilities
   130                                               """
   131    829522     400763.0      0.5      0.5      if n == 0:
   132    195512     192668.0      1.0      0.2          return np.array([], dtype="int"), 0
   133    634010     313410.0      0.5      0.4      if rng is None:
   134                                                   rng = np.random.RandomState()
   135    634010     284402.0      0.4      0.3      if availabilities is None:
   136                                                   availabilities = np.full((len(mask), 1), True)
   137    634010     288692.0      0.5      0.3      group = []
   138    634010     442747.0      0.7      0.5      mask = mask.copy()
   139
   140    634010     337731.0      0.5      0.4      def update_availabilities_with_mask(availabilities, mask):
   141                                                   return availabilities & mask.reshape(-1, 1)
   142
   143    634010    2025607.0      3.2      2.4      availabilities = update_availabilities_with_mask(availabilities, mask).copy()
   144    634010    3601909.0      5.7      4.2      av_sums: np.ndarray = np.sum(availabilities, axis=1)
   145    634010     908285.0      1.4      1.1      nonzero_av_mask = av_sums > 0
   146    634010     368691.0      0.6      0.4      if not any(nonzero_av_mask):
   147                                                   raise IncompatibleAvailabilities(
   148                                                       "Only zero availabilities left, cannot assign people to group"
   149                                                   )
   150    634010    1549405.0      2.4      1.8      lowest_availability = av_sums[nonzero_av_mask].min()
   151    634010     969080.0      1.5      1.1      idx_lowest_availabilities = (av_sums == lowest_availability).nonzero()[0]
   152    634010    6024992.0      9.5      7.0      idx_first_person = rng.choice(idx_lowest_availabilities)
   153    634010     388905.0      0.6      0.5      assert mask[idx_first_person]
   154    634010     359151.0      0.6      0.4      base_availability = availabilities[idx_first_person]
   155    634010     343234.0      0.5      0.4      group.append(idx_first_person)
   156    634010     363162.0      0.6      0.4      mask[idx_first_person] = False
   157    634010    1386313.0      2.2      1.6      availabilities = update_availabilities_with_mask(availabilities, mask)
   158    634010     331805.0      0.5      0.4      n -= 1
   159    634010     314704.0      0.5      0.4      assert n >= 1
   160   1903256     997854.0      0.5      1.2      for _ in range(n):
   161   1269406    2276676.0      1.8      2.7          if mask.sum() == 0:
   162                                                       raise IncompatibleAvailabilities("Mask is all False.")
   163   1269406    2163600.0      1.7      2.5          joint_availabilities = availabilities & base_availability
   164   1269406    7063490.0      5.6      8.2          av_sums = np.sum(availabilities, axis=1)
   165   1269406    6531218.0      5.1      7.6          joint_av_sums = np.sum(joint_availabilities, axis=1)
   166   3808218   11423370.0      3.0     13.3          probs = np.min(
   167   1269406    5419519.0      4.3      6.3              (np.full_like(joint_av_sums, max_joint_av_boon), joint_av_sums), axis=0
   168   1269406    1670670.0      1.3      2.0          ) / (wasted_resource_offset + av_sums)
   169   1269406    2335362.0      1.8      2.7          if probs.sum() == 0:
   170       160        232.0      1.4      0.0              raise IncompatibleAvailabilities
   171   1269246    2958294.0      2.3      3.5          probs /= probs.sum()
   172   1269246   14625759.0     11.5     17.1          idx_next_person = rng.choice(len(mask), p=probs)
   173   1269246    1269662.0      1.0      1.5          base_availability &= availabilities[idx_next_person]
   174   1269246     703986.0      0.6      0.8          mask[idx_next_person] = False
   175   1269246    2796449.0      2.2      3.3          availabilities = update_availabilities_with_mask(availabilities, mask)
   176   1269246     782836.0      0.6      0.9          group.append(idx_next_person)
   177    633850    1425337.0      2.2      1.7      return np.array(group), base_availability.sum()
```