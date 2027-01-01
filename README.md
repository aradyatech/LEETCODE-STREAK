# LEETCODE-STREAK
DAY 5
class Solution {
public:
    bool isRectangleOverlap(vector<int>& rec1, vector<int>& rec2) {

        // No overlap in X direction
        if (rec1[2] <= rec2[0] || rec2[2] <= rec1[0])
            return false;

        // No overlap in Y direction
        if (rec1[3] <= rec2[1] || rec2[3] <= rec1[1])
            return false;

        return true;
    }
};
DAY 6 
class Solution {
public:
    int maxPalindromes(string s, int k) {

        int n = s.size();

        // dp[i][j] = true if s[i...j] is palindrome
        vector<vector<bool>> dp(n, vector<bool>(n, false));

        // Length 1
        for (int i = 0; i < n; i++) {
            dp[i][i] = true;
        }

        // Length 2 onwards
        for (int len = 2; len <= n; len++) {

            for (int i = 0; i + len - 1 < n; i++) {

                int j = i + len - 1;

                if (s[i] == s[j]) {

                    if (len == 2)
                        dp[i][j] = true;
                    else
                        dp[i][j] = dp[i + 1][j - 1];
                }
            }
        }

        int ans = 0;
        int lastEnd = -1;

        // Greedily choose palindrome with earliest ending position
        for (int r = 0; r < n; r++) {

            for (int l = lastEnd + 1; l <= r; l++) {

                if (r - l + 1 >= k && dp[l][r]) {

                    ans++;
                    lastEnd = r;

                    break;
                }
                day 7 
                class Solution {
public:
    long long power(long long a, long long b, long long mod) {
        long long res = 1;

        while (b > 0) {
            if (b & 1)
                res = res * a % mod;

            a = a * a % mod;
            b >>= 1;
        }

        return res;
    }

    int numberOfSets(int n, int k) {
        const long long MOD = 1000000007;

        int N = n + k - 1;
        int R = 2 * k;

        // factorial
        vector<long long> fact(N + 1, 1);

        for (int i = 1; i <= N; i++)
            fact[i] = fact[i - 1] * i % MOD;

        // C(N,R) = fact[N] / (fact[R] * fact[N-R])
        long long numerator = fact[N];

        long long denominator =
            fact[R] * fact[N - R] % MOD;

        // Modular inverse using Fermat's Little Theorem
        long long inverse =
            power(denominator, MOD - 2, MOD);

        return numerator * inverse % MOD;
    }
};

day 7
class Solution {
public:
    int minSumOfLengths(vector<int>& arr, int target) {
        int n = arr.size();
        const int INF = 1e9;

        vector<int> dp(n + 1, INF);

        int left = 0;
        int sum = 0;
        int ans = INF;

        for (int right = 0; right < n; right++) {
            sum += arr[right];

            while (sum > target) {
                sum -= arr[left];
                left++;
            }

            // Current subarray has sum = target
            if (sum == target) {
                int len = right - left + 1;

                // Check if a previous non-overlapping subarray exists
                if (dp[left] != INF) {
                    ans = min(ans, len + dp[left]);
                }

                // Minimum target-subarray length ending at/before right
                dp[right + 1] = min(dp[right], len);
            } 
            else {
                dp[right + 1] = dp[right];
            }
        }

        return ans == INF ? -1 : ans;
    }
};

day 8 
class Solution {
public:
    vector<string> maxNumOfSubstrings(string s) {
        vector<int> first(26, -1);
        vector<int> last(26, -1);

        // First and last occurrence
        for (int i = 0; i < s.size(); i++) {
            int c = s[i] - 'a';

            if (first[c] == -1)
                first[c] = i;

            last[c] = i;
        }

        // Store valid intervals {start, end}
        vector<pair<int, int>> intervals;

        for (int i = 0; i < s.size(); i++) {
            int c = s[i] - 'a';

            // Only start from first occurrence
            if (first[c] != i)
                continue;

            int end = last[c];
            bool valid = true;

            for (int j = i; j <= end; j++) {
                int x = s[j] - 'a';

                // This character appeared before i,
                // so we cannot make a valid substring
                if (first[x] < i) {
                    valid = false;
                    break;
                }

                // Need to include all occurrences of this character
                end = max(end, last[x]);
            }

            if (valid)
                intervals.push_back({i, end});
        }

        // Earliest ending interval first.
        // If same end, later start = shorter substring.
        sort(intervals.begin(), intervals.end(),
             [](pair<int, int> a, pair<int, int> b) {
                 if (a.second != b.second)
                     return a.second < b.second;

                 return a.first > b.first;
             });

        vector<string> ans;
        int prevEnd = -1;

        for (auto interval : intervals) {
            int start = interval.first;
            int end = interval.second;

            if (start > prevEnd) {
                ans.push_back(s.substr(start, end - start + 1));
                prevEnd = end;
            }
        }

        return ans;
    }

    day 9 
    class Solution {
public:
    bool checkOverlap(int radius, int xCenter, int yCenter, 
                      int x1, int y1, int x2, int y2) {
        
        // Circle center ke nearest rectangle point
        int x = max(x1, min(xCenter, x2));
        int y = max(y1, min(yCenter, y2));
        
        // Distance squared
        int dx = xCenter - x;
        int dy = yCenter - y;
        
        return dx * dx + dy * dy <= radius * radius;
    }
};
};
            }
        }

        return ans;
    }
};

day 10
class Solution {
public:
    int reverseDegree(string s) {
        int ans = 0;

        for (int i = 0; i < s.length(); i++) {
            int reversePos = 26 - (s[i] - 'a');
            int stringPos = i + 1;

day 11 
class Solution {
public:
    vector<long long> resultArray(vector<int>& nums, int k) {
        vector<long long> ans(k, 0);
        
        vector<long long> dp(k, 0);

        for (int num : nums) {
            vector<long long> newDp(k, 0);

            // Subarray containing only num
            newDp[num % k]++;

            // Extend all previous subarrays
            for (int r = 0; r < k; r++) {
                if (dp[r] > 0) {
                    int newRemainder = (1LL * r * num) % k;
                    newDp[newRemainder] += dp[r];
                }
            }

            // Add counts to final answer
            for (int r = 0; r < k; r++) {
                ans[r] += newDp[r];
            }

            dp = newDp;
        }

        return ans;
    }
};
day 12 
class Solution {
    struct Node {
        int prod;
        int cnt[5];

        Node(int k = 5) {
            prod = 1;
            for (int i = 0; i < 5; i++)
                cnt[i] = 0;
        }
    };

    int k;
    vector<Node> tree;

    Node merge(Node &L, Node &R) {
        Node res;

        // Product of complete segment
        res.prod = (L.prod * R.prod) % k;

        // Prefixes completely inside left segment
        for (int r = 0; r < k; r++) {
            res.cnt[r] = L.cnt[r];
        }

        // Prefixes that take all of left
        // and some prefix of right
        for (int r = 0; r < k; r++) {
            int newRem = (L.prod * r) % k;
            res.cnt[newRem] += R.cnt[r];
        }

        return res;
    }

    void build(int node, int l, int r, vector<int>& nums) {
        if (l == r) {
            int rem = nums[l] % k;

            tree[node].prod = rem;
            tree[node].cnt[rem] = 1;

            return;
        }

        int mid = (l + r) / 2;

        build(node * 2, l, mid, nums);
        build(node * 2 + 1, mid + 1, r, nums);

        tree[node] = merge(tree[node * 2], tree[node * 2 + 1]);
    }

    void update(int node, int l, int r, int idx, int val) {
        if (l == r) {
            int rem = val % k;

            tree[node] = Node();
            tree[node].prod = rem;
            tree[node].cnt[rem] = 1;

            return;
        }

        int mid = (l + r) / 2;

        if (idx <= mid)
            update(node * 2, l, mid, idx, val);
        else
            update(node * 2 + 1, mid + 1, r, idx, val);

        tree[node] = merge(tree[node * 2], tree[node * 2 + 1]);
    }

    Node query(int node, int l, int r, int ql, int qr) {
        // Completely inside
        if (ql <= l && r <= qr)
            return tree[node];

        int mid = (l + r) / 2;

        // Only left
        if (qr <= mid)
            return query(node * 2, l, mid, ql, qr);

        // Only right
        if (ql > mid)
            return query(node * 2 + 1, mid + 1, r, ql, qr);

        // Both sides
        Node L = query(node * 2, l, mid, ql, qr);
        Node R = query(node * 2 + 1, mid + 1, r, ql, qr);

        return merge(L, R);
    }

public:
    vector<int> resultArray(vector<int>& nums, int K,
                            vector<vector<int>>& queries) {

        k = K;

        int n = nums.size();

        tree.resize(4 * n);

        build(1, 0, n - 1, nums);

        vector<int> ans;

        for (auto &q : queries) {

            int index = q[0];
            int value = q[1];
            int start = q[2];
            int x = q[3];

            // Permanent update
            update(1, 0, n - 1, index, value);

            // Query [start ... n-1]
            Node res = query(1, 0, n - 1, start, n - 1);

            ans.push_back(res.cnt[x]);
        }

        return ans;
    }
};

            ans += reversePos * stringPos;
        }

        return ans;
    }
};

day 15
class Solution {
public:
    int digitSum(int n) {
        int sum = 0;

        while (n > 0) {
            sum += n % 10;
            n /= 10;
        }

        return sum;
    }

    int smallestIndex(vector<int>& nums) {
        for (int i = 0; i < nums.size(); i++) {
            if (digitSum(nums[i]) == i) {
                return i;
            }
        }

        return -1;
    }
};
class Solution {
public:
    string s;
    int i;

    // Parses an expression until '}' or end
    set<string> parseExpression() {
        set<string> result;

        // First parse concatenated terms
        set<string> current = parseTerm();

        // Add current results
        result.insert(current.begin(), current.end());

        // Handle union: a,b,c
        while (i < s.size() && s[i] == ',') {
            i++;  // skip ','

            set<string> next = parseTerm();
            result.insert(next.begin(), next.end());
        }

        return result;
    }

    // Parses concatenation: ab{c,d}e
    set<string> parseTerm() {
        set<string> result;
        result.insert("");

        while (i < s.size() && s[i] != '}' && s[i] != ',') {

            set<string> part;

            // Single character
            if (s[i] >= 'a' && s[i] <= 'z') {
                part.insert(string(1, s[i]));
                i++;
            }

            // Braced expression
            else if (s[i] == '{') {
                i++;  // skip '{'

                part = parseExpression();

                i++;  // skip '}'
            }

            // Cartesian product for concatenation
            set<string> temp;

            for (string a : result) {
                for (string b : part) {
                    temp.insert(a + b);
                }
            }

            result = temp;
        }

        return result;
    }

    vector<string> braceExpansionII(string expression) {
        s = expression;
        i = 0;

        set<string> ans = parseExpression();

        return vector<string>(ans.begin(), ans.end());
    }
};
day 34

class Solution {
public:
    long long maxAlternatingSum(vector<int>& nums) {
        sort(nums.begin(), nums.end(),
             [](int a, int b) {
                 return 1LL * a * a > 1LL * b * b;
             });

        long long ans = 0;
        int n = nums.size();

        for (int i = 0; i < n; i++) {
            long long sq = 1LL * nums[i] * nums[i];

            if (i < (n + 1) / 2) {
                ans += sq;
            } else {
                ans -= sq;
            }
        }

        return ans;
    }
};

class Solution {
public:
    int digitSum(int n) {
        int sum = 0;
        while (n > 0) {
            sum += n % 10;
            n /= 10;
        }
        return sum;
    }

    int minSwaps(vector<int>& nums) {
        int n = nums.size();
        vector<pair<int, int>> arr;

        for (int i = 0; i < n; i++) {
            arr.push_back({digitSum(nums[i]), nums[i]});
        }

        sort(arr.begin(), arr.end());

        unordered_map<int, int> pos;
        for (int i = 0; i < n; i++) {
            pos[arr[i].second] = i;
        }

        int swaps = 0;
        vector<bool> visited(n, false);

        for (int i = 0; i < n; i++) {
            if (visited[i] || pos[nums[i]] == i) {
                visited[i] = true;
                continue;
            }

            int cycleSize = 0;
            int j = i;

            while (!visited[j]) {
                visited[j] = true;
                j = pos[nums[j]];
                cycleSize++;
            }

            if (cycleSize > 1) {
                swaps += cycleSize - 1;
            }
        }

        return swaps;
    }
};


class Solution {
public:
    const int MOD = 1e9 + 7;
    vector<vector<long long>> comb;

    int solve(vector<int>& nums) {
        int n = nums.size();

        if (n <= 2) return 1;

        vector<int> left, right;

        for (int i = 1; i < n; i++) {
            if (nums[i] < nums[0])
                left.push_back(nums[i]);
            else
                right.push_back(nums[i]);
        }

        long long ways = comb[n - 1][left.size()];

        ways = ways * solve(left) % MOD;
        ways = ways * solve(right) % MOD;

        return ways;
    }

    int numOfWays(vector<int>& nums) {
        int n = nums.size();

        comb.assign(n + 1, vector<long long>(n + 1, 1));

        for (int i = 2; i <= n; i++) {
            for (int j = 1; j < i; j++) {
                comb[i][j] =
                    (comb[i - 1][j - 1] + comb[i - 1][j]) % MOD;
            }
        }

        return (solve(nums) - 1 + MOD) % MOD;
    }
};

class Solution {
public:
    int sortableIntegers(vector<int>& nums) {
        int n = nums.size();

        vector<int> prefMax(n + 1, 0);
        vector<int> suffMin(n + 1, 1e9);
        vector<int> prefDrop(n, 0);

        for (int i = 0; i < n; i++) {
            prefMax[i + 1] = max(prefMax[i], nums[i]);
        }

        for (int i = n - 1; i >= 0; i--) {
            suffMin[i] = min(nums[i], suffMin[i + 1]);
        }

        for (int i = 1; i < n; i++) {
            prefDrop[i] = prefDrop[i - 1]
                        + (nums[i - 1] > nums[i]);
        }

        auto check = [&](int k) {
            for (int start = 0; start < n; start += k) {
                int end = start + k - 1;

class Solution {
public:
    vector<int> toggleLightBulbs(vector<int>& bulbs) {
        vector<int> freq(101, 0);
        vector<int> ans;

        for (int x : bulbs) {
            freq[x] ^= 1;
        }

        for (int i = 1; i <= 100; i++) {
            if (freq[i] == 1) {
                ans.push_back(i);
            }
        }

        return ans;
    }
};

                int drops = prefDrop[end] - prefDrop[start];

                if (nums[end] > nums[start]) {
                    drops++;
                }

                if (drops > 1 || prefMax[start] > suffMin[start]) {
                    return false;
                }
            }

            return true;
        };

        int ans = 0;

        for (int i = 1; i <= n / i; i++) {
            if (n % i == 0) {
                if (check(i)) {
                    ans += i;
                }

                int other = n / i;

                if (i != other && check(other)) {
                    ans += other;
                }
            }
        }

        return ans;
    }
};

class Solution {
public:
    string digitSum(string s, int k) {
        while (s.size() > k) {
            string ans = "";

            for (int i = 0; i < s.size(); i += k) {
                int sum = 0;

                for (int j = i; j < min(i + k, (int)s.size()); j++) {
                    sum += s[j] - '0';
                }

                ans += to_string(sum);
            }

            s = ans;
        }

        return s;
    }
};

class Solution {
public:
    int smallestUniqueSubarray(vector<int>& nums) {
        int n = nums.size();

        vector<int> sa(n), rank(n), temp(n);
        iota(sa.begin(), sa.end(), 0);

        sort(sa.begin(), sa.end(), [&](int a, int b) {
            return nums[a] < nums[b];
        });

        int r = 0;
        for (int i = 0; i < n; i++) {
            if (i > 0 && nums[sa[i]] != nums[sa[i - 1]])
                r++;
            rank[sa[i]] = r;
        }

        // Build suffix array
        for (int k = 1; k < n; k *= 2) {
            sort(sa.begin(), sa.end(), [&](int a, int b) {
                if (rank[a] != rank[b])
                    return rank[a] < rank[b];

                int x = (a + k < n) ? rank[a + k] : -1;
                int y = (b + k < n) ? rank[b + k] : -1;

                return x < y;
            });

            temp[sa[0]] = 0;

            for (int i = 1; i < n; i++) {
                int a = sa[i - 1];
                int b = sa[i];

                int x = (a + k < n) ? rank[a + k] : -1;
                int y = (b + k < n) ? rank[b + k] : -1;

                temp[b] = temp[a] +
                    (rank[a] != rank[b] || x != y);
            }

            rank = temp;

            if (rank[sa[n - 1]] == n - 1)
                break;
        }

        // Build LCP array using Kasai
        vector<int> pos(n), lcp(n, 0);

        for (int i = 0; i < n; i++)
            pos[sa[i]] = i;

        int h = 0;

        for (int i = 0; i < n; i++) {
            int p = pos[i];

            if (p == 0) {
                h = 0;
                continue;
            }

            int j = sa[p - 1];

            while (i + h < n && j + h < n &&
                   nums[i + h] == nums[j + h])
                h++;

            lcp[p] = h;

            if (h > 0) h--;
        }

        // Find minimum unique subarray length
        int ans = n;

        for (int i = 0; i < n; i++) {
            int p = pos[i];

            int mx = lcp[p];

            if (p + 1 < n)
                mx = max(mx, lcp[p + 1]);

            // Ensure the subarray fits inside nums
            if (mx < n - i)
                ans = min(ans, mx + 1);
        }

        return ans;
    }
};


class Solution {
public:
    int maximumSaleItems(vector<vector<int>>& items, int budget) {
        int n = items.size();

        vector<int> freq(n + 1, 0);

        int minPrice = INT_MAX;

        // Count frequencies of factors
        for (auto &it : items) {
            freq[it[0]]++;
            minPrice = min(minPrice, it[1]);
        }

        // Count all items whose factors are multiples
        vector<int> gain(n + 1, 0);

        for (int i = 1; i <= n; i++) {
            for (int j = i; j <= n; j += i) {
                gain[i] += freq[j];
            }
            gain[i]--;
        }

        // Sort items by price
        sort(items.begin(), items.end(),
             [](const vector<int>& a, const vector<int>& b) {
                 return a[1] < b[1];
             });

        long long ans = 0;
        long long rem = budget;

        // Buy profitable copies (each gives 2 items)
        for (auto &it : items) {
            int factor = it[0];
            int price = it[1];

            // Two cheapest normal copies are better
            if (price >= 2LL * minPrice)
                break;

            if (gain[factor] <= 0)
                continue;

            long long take = min(
                (long long)gain[factor],
                rem / price
            );

            ans += 2 * take;
            rem -= take * price;
        }

        // Spend remaining budget on cheapest items
        ans += rem / minPrice;

        return (int)ans;
    }
};


class Solution {
public:
    vector<int> parent, sz;

    int find(int x) {
        if (parent[x] != x)
            parent[x] = find(parent[x]);
        return parent[x];
    }

    void unite(int a, int b) {
        a = find(a);
        b = find(b);

        if (a == b) return;

        if (sz[a] < sz[b])
            swap(a, b);

        parent[b] = a;
        sz[a] += sz[b];
    }

    vector<bool> friendRequests(int n,
        vector<vector<int>>& restrictions,
        vector<vector<int>>& requests) {

        parent.resize(n);
        sz.assign(n, 1);
        iota(parent.begin(), parent.end(), 0);

        vector<bool> ans;

        for (auto &req : requests) {
            int u = find(req[0]);
            int v = find(req[1]);

            if (u == v) {
                ans.push_back(true);
                continue;
            }

            bool valid = true;

            for (auto &r : restrictions) {
                int x = find(r[0]);
                int y = find(r[1]);

                if ((x == u && y == v) ||
                    (x == v && y == u)) {
                    valid = false;
                    break;
                }
            }

            if (valid) {
                unite(u, v);
                ans.push_back(true);
            } else {
                ans.push_back(false);
            }
        }

        return ans;
    }
};

class Solution {
public:
    vector<int> sortItems(int n, int m, vector<int>& group,
                         vector<vector<int>>& beforeItems) {

        // Assign unique groups to ungrouped items
        for (int i = 0; i < n; i++) {
            if (group[i] == -1)
                group[i] = m++;
        }

        vector<vector<int>> groupGraph(m);
        vector<vector<int>> itemGraph(n);
        vector<vector<int>> groupItems(m);

        vector<int> groupIndegree(m, 0);
        vector<int> itemIndegree(n, 0);

        // Store items in their respective groups
        for (int i = 0; i < n; i++) {
            groupItems[group[i]].push_back(i);
        }

        // Build both graphs
        for (int i = 0; i < n; i++) {
            for (int prev : beforeItems[i]) {

                if (group[prev] == group[i]) {
                    itemGraph[prev].push_back(i);
                    itemIndegree[i]++;
                }
                else {
                    groupGraph[group[prev]].push_back(group[i]);
                    groupIndegree[group[i]]++;
                }
            }
        }

        // Topological sort of groups
        queue<int> q;

        for (int i = 0; i < m; i++) {
            if (groupIndegree[i] == 0)
                q.push(i);
        }

        vector<int> groupOrder;

        while (!q.empty()) {
            int u = q.front();
            q.pop();

            groupOrder.push_back(u);

            for (int v : groupGraph[u]) {
                if (--groupIndegree[v] == 0)
                    q.push(v);
            }
        }

        if (groupOrder.size() != m)
            return {};

        vector<int> ans;

        // Topological sort of items within each group
        for (int g : groupOrder) {

            queue<int> temp;

            for (int item : groupItems[g]) {
                if (itemIndegree[item] == 0)
                    temp.push(item);
            }

            int count = 0;

            while (!temp.empty()) {
                int u = temp.front();
                temp.pop();

                ans.push_back(u);
                count++;

                for (int v : itemGraph[u]) {
                    if (--itemIndegree[v] == 0)
                        temp.push(v);
                }
            }

            if (count != groupItems[g].size())
                return {};
        }

        return ans;
    }
};

class Solution {
public:
    vector<vector<int>> validArrangement(vector<vector<int>>& pairs) {
        unordered_map<int, vector<int>> adj;
        unordered_map<int, int> in, out;

        for (auto &p : pairs) {
            adj[p[0]].push_back(p[1]);
            out[p[0]]++;
            in[p[1]]++;
        }

        int start = pairs[0][0];

        for (auto &[node, degree] : out) {
            if (degree - in[node] == 1) {
                start = node;
                break;
            }
        }

        vector<int> path;
        stack<int> st;
        st.push(start);

        while (!st.empty()) {
            int node = st.top();

            if (!adj[node].empty()) {
                int next = adj[node].back();
                adj[node].pop_back();
                st.push(next);
            } 
            else {
                path.push_back(node);
                st.pop();
            }
        }

        reverse(path.begin(), path.end());

        vector<vector<int>> ans;

        for (int i = 1; i < path.size(); i++) {
            ans.push_back({path[i - 1], path[i]});
        }

        return ans;
    }
};
day 103 
class Solution {
public:
    long long subArrayRanges(vector<int>& nums) {
        int n = nums.size();

        long long minSum = 0, maxSum = 0;
        vector<int> st;

        // Sum of subarray minimums
        for (int i = 0; i <= n; i++) {
            while (!st.empty() &&
                   (i == n || nums[st.back()] >= nums[i])) {
                int mid = st.back();
                st.pop_back();

                int left = st.empty() ? -1 : st.back();
                int right = i;

                minSum += 1LL * nums[mid] *
                          (mid - left) * (right - mid);
            }
            st.push_back(i);
        }

        st.clear();

        // Sum of subarray maximums
        for (int i = 0; i <= n; i++) {
            while (!st.empty() &&
                   (i == n || nums[st.back()] <= nums[i])) {
                int mid = st.back();
                st.pop_back();

                int left = st.empty() ? -1 : st.back();
                int right = i;

                maxSum += 1LL * nums[mid] *
                          (mid - left) * (right - mid);
            }
            st.push_back(i);
        }

        return maxSum - minSum;
    }
};

class Solution {
public:
    int minDeletion(string s, int k) {
        vector<int> freq(26, 0);

        for (char c : s) {
            freq[c - 'a']++;
        }

        vector<int> v;

        for (int f : freq) {
            if (f > 0) {
                v.push_back(f);
            }
        }

        sort(v.begin(), v.end());

        int ans = 0;
        int remove = v.size() - k;

        for (int i = 0; i < remove; i++) {
            ans += v[i];
        }

        return ans;
    }
};
day 105
class Solution {
public:
    long long appealSum(string s) {
        long long ans = 0;
        long long cur = 0;
        vector<int> last(26, -1);

        for (int i = 0; i < s.size(); i++) {
            int idx = s[i] - 'a';

            cur += i - last[idx];

            last[idx] = i;

            ans += cur;
        }

        return ans;
    }
};
day 106

class Solution {
public:
    int minLights(vector<int>& lights) {
        int n = lights.size();

        vector<int> diff(n + 1, 0);

        // Mark coverage of existing bulbs
        for (int i = 0; i < n; i++) {
            if (lights[i] > 0) {
                int l = max(0, i - lights[i]);
                int r = min(n - 1, i + lights[i]);

                diff[l]++;
                diff[r + 1]--;
            }
        }

        int ans = 0;
        int cover = 0;

        for (int i = 0; i < n; i++) {
            cover += diff[i];

            if (cover == 0) {
                // Place bulb at the best position
                int pos = min(i + 1, n - 1);

                int l = max(0, pos - 1);
                int r = min(n - 1, pos + 1);

                ans++;

                // Update coverage immediately
                cover++;
                diff[r + 1]--;
            }
        }

        return ans;
    }
};


class Solution {
public:
    int bulbSwitch(int n) {
        return sqrt(n);
    }
};
class Solution {
public:
    int maxProfit(int n, vector<vector<int>>& edges, vector<int>& score) {
        vector<int> pre(n, 0);

        for (auto &e : edges) {
            pre[e[1]] |= (1 << e[0]);
        }

        int total = 1 << n;
        vector<int> dp(total, -1);
        dp[0] = 0;

        for (int mask = 0; mask < total; mask++) {
            if (dp[mask] == -1) continue;

            int pos = __builtin_popcount(mask) + 1;

            for (int i = 0; i < n; i++) {
                if (mask & (1 << i)) continue;

                if ((mask & pre[i]) == pre[i]) {
                    int nextMask = mask | (1 << i);

                    dp[nextMask] = max(dp[nextMask],
                        dp[mask] + score[i] * pos);
                }
            }
        }

        return dp[total - 1];
    }
};
