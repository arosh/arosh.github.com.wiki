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