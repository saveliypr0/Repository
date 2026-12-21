#include <algorithm>
#include <fstream>
#include <iomanip>
#include <iostream>

struct Result {
    int work = 0, over = 0;
    double peak = 4;
};

Result simulate(int id, int limit, double heat, int period,
                int hours, std::ostream& log) {
    Result r;
    double t = 4;
    for (int h = 1; h <= hours; ++h) {
        bool on = t >= limit;
        bool door = h % period == 0;
        log << id << ';' << h << ';' << t << ';'
            << on << ';' << door << ';';
        if (on) {
            t -= 3;
            ++r.work;
        }
        t = std::max(0.0, t + heat + (door ? 2 : 0));
        r.peak = std::max(r.peak, t);
        if (t > 8) ++r.over;
        log << t << ';' << r.work << ';' << r.over << '\n';
    }
    return r;
}

int main() {
    std::ofstream log("hours.csv");
    std::ofstream table("results.csv");
    log << "id;hour;start_C;on;door;end_C;work_h;over_h\n";
    table << "id;heat_C_h;period_h;limit_C;work_h;kWh;"
             "peak_C;over_h\n";
    std::cout << "No | C/h | Door h | Limit C | Work h |"
                 "  kWh | Max C | >8 h\n";
    std::cout << std::fixed << std::setprecision(1);
    int id = 0;
    for (double a : {0.5, 1.0})
        for (int d : {6, 3})
            for (int b : {4, 6, 8}) {
                Result r = simulate(++id, b, a, d, 168, log);
                double e = 0.2 * r.work;
                table << id << ';' << a << ';' << d << ';'
                      << b << ';' << r.work << ';' << e
                      << ';' << r.peak << ';' << r.over << '\n';
                using std::setw;
                std::cout << setw(2) << id << " | " << a
                          << " | " << setw(6) << d
                          << " | " << setw(7) << b
                          << " | " << setw(6) << r.work
                          << " | " << setw(4) << e
                          << " | " << setw(5) << r.peak
                          << " | " << setw(4) << r.over << '\n';
            }
    log.close();
    table.close();
    if (!log || !table) {
        std::cerr << "CSV write error\n";
        return 1;
    }
    return 0;
}
