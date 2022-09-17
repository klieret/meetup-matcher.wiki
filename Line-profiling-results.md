# _pair_up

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

# Sample

```
Timer unit: 1e-06 s

Total time: 57.1101 s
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
   131    829522     312455.0      0.4      0.5      if n == 0:
   132    195512     154890.0      0.8      0.3          return np.array([], dtype="int"), 0
   133    634010     244816.0      0.4      0.4      if rng is None:
   134                                                   rng = np.random.RandomState()
   135    634010     224213.0      0.4      0.4      if availabilities is None:
   136                                                   availabilities = np.full((len(mask), 1), True)
   137    634010     224591.0      0.4      0.4      group = []
   138    634010     345558.0      0.5      0.6      mask = mask.copy()
   139
   140    634010     266200.0      0.4      0.5      def update_availabilities_with_mask(availabilities, mask):
   141                                                   return availabilities & mask.reshape(-1, 1)
   142
   143    634010    1612041.0      2.5      2.8      availabilities = update_availabilities_with_mask(availabilities, mask).copy()
   144    634010    2855311.0      4.5      5.0      av_sums: np.ndarray = np.sum(availabilities, axis=1)
   145    634010     724283.0      1.1      1.3      nonzero_av_mask = av_sums > 0
   146    634010     289836.0      0.5      0.5      if not any(nonzero_av_mask):
   147                                                   raise IncompatibleAvailabilities(
   148                                                       "Only zero availabilities left, cannot assign people to group"
   149                                                   )
   150    634010    1229797.0      1.9      2.2      lowest_availability = av_sums[nonzero_av_mask].min()
   151    634010     762289.0      1.2      1.3      idx_lowest_availabilities = (av_sums == lowest_availability).nonzero()[0]
   152    634010    4814774.0      7.6      8.4      idx_first_person = rng.choice(idx_lowest_availabilities)
   153    634010     308589.0      0.5      0.5      assert mask[idx_first_person]
   154    634010     281255.0      0.4      0.5      base_availability = availabilities[idx_first_person]
   155    634010     274915.0      0.4      0.5      group.append(idx_first_person)
   156    634010     278753.0      0.4      0.5      mask[idx_first_person] = False
   157    634010    1090927.0      1.7      1.9      availabilities = update_availabilities_with_mask(availabilities, mask)
   158    634010     262058.0      0.4      0.5      n -= 1
   159    634010     249645.0      0.4      0.4      assert n >= 1
   160   1903256     777213.0      0.4      1.4      for _ in range(n):
   161   1269406    1822815.0      1.4      3.2          if mask.sum() == 0:
   162                                                       raise IncompatibleAvailabilities("Mask is all False.")
   163   1269406    1706088.0      1.3      3.0          joint_availabilities = availabilities & base_availability
   164   1269406    5558249.0      4.4      9.7          av_sums = np.sum(availabilities, axis=1)
   165   1269406    5153821.0      4.1      9.0          joint_av_sums = np.sum(joint_availabilities, axis=1)
   166   2538812    2765928.0      1.1      4.8          probs = np.minimum(max_joint_av_boon, joint_av_sums) / (
   167   1269406    1159238.0      0.9      2.0              wasted_resource_offset + av_sums
   168                                                   )
   169   1269406    1820029.0      1.4      3.2          if probs.sum() == 0:
   170       160        175.0      1.1      0.0              raise IncompatibleAvailabilities
   171   1269246    2340028.0      1.8      4.1          probs /= probs.sum()
   172   1269246   11725065.0      9.2     20.5          idx_next_person = rng.choice(len(mask), p=probs)
   173   1269246     980884.0      0.8      1.7          base_availability &= availabilities[idx_next_person]
   174   1269246     524976.0      0.4      0.9          mask[idx_next_person] = False
   175   1269246    2212088.0      1.7      3.9          availabilities = update_availabilities_with_mask(availabilities, mask)
   176   1269246     610854.0      0.5      1.1          group.append(idx_next_person)
   177    633850    1145473.0      1.8      2.0      return np.array(group), base_availability.sum()

```