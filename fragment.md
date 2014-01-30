```cpp
#include <random>
std::random_device seed_gen;
std::mt19937 engine(seed_gen());
std::normal_distribution<double> dist(0.0, 1.0);

dist(engine);
```

```cpp
double normalize(const double theta) {
  const double pi = M_PI;
  double t = theta - (2*pi)*(int)(theta / (2*pi));
  if(t < 0.0) t += 2*pi;
  return t;
}
```

```cpp
int X = ...;
int a[10] = { ... };

bool check_lb(int k) {
    if(k < 0 || 10 <= k) return false;
    return a[k] <= X;
}

bool check_ub(int k) {
    if(k < 0 || 10 <= k) return false;
    return X < a[k];
}

int lower_bound() {
    int ans = 0;
    int b   = 10 - 1;
    while(b > 0) {
        if(check_lb(ans + b)) ans += b;
        else b /= 2;
    }
    return ans;
}

int upper_bound() {
    int ans = 10 - 1;
    int b   = 10 - 1;
    while(b > 0) {
        if(check_ub(ans - b)) ans -= b;
        else b /= 2;
    }
    return ans;
}
```