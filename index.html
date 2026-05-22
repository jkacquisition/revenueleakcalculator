import { useState, useRef, useEffect } from "react";

const BOOKING_URL = "https://calendly.com/jkacquisition/ansjka";

function AnimatedNumber({ value, prefix = "$", suffix = "" }) {
  const [display, setDisplay] = useState(0);
  const ref = useRef(null);
  useEffect(() => {
    let start = 0;
    const end = value;
    const duration = 800;
    const startTime = performance.now();
    function tick(now) {
      const elapsed = now - startTime;
      const progress = Math.min(elapsed / duration, 1);
      const eased = 1 - Math.pow(1 - progress, 3);
      setDisplay(Math.round(start + (end - start) * eased));
      if (progress < 1) ref.current = requestAnimationFrame(tick);
    }
    ref.current = requestAnimationFrame(tick);
    return () => cancelAnimationFrame(ref.current);
  }, [value]);
  return (
    <span>
      {prefix}
      {display.toLocaleString()}
      {suffix}
    </span>
  );
}

function LockIcon() {
  return (
    <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round">
      <rect x="3" y="11" width="18" height="11" rx="2" ry="2" />
      <path d="M7 11V7a5 5 0 0 1 10 0v4" />
    </svg>
  );
}

function CheckIcon() {
  return (
    <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#ffffff" strokeWidth="2.5" strokeLinecap="round" strokeLinejoin="round">
      <polyline points="20 6 9 17 4 12" />
    </svg>
  );
}

function BarSegment({ label, amount, total, color, delay }) {
  const pct = total > 0 ? (amount / total) * 100 : 0;
  return (
    <div style={{ marginBottom: 16, animation: `fadeSlideUp 0.5s ease ${delay}s both` }}>
      <div style={{ display: "flex", justifyContent: "space-between", marginBottom: 6, fontSize: 13, fontFamily: "'DM Sans', sans-serif" }}>
        <span style={{ color: "#888" }}>{label}</span>
        <span style={{ color: "#fff", fontWeight: 700 }}>${amount.toLocaleString()}</span>
      </div>
      <div style={{ height: 6, borderRadius: 3, background: "rgba(255,255,255,0.08)" }}>
        <div style={{ height: "100%", borderRadius: 3, width: `${pct}%`, background: color, transition: "width 0.8s cubic-bezier(0.22,1,0.36,1)" }} />
      </div>
    </div>
  );
}

function RecommendationCard({ icon, title, description, fixes, savings, delay, color }) {
  return (
    <div
      style={{
        background: "rgba(255,255,255,0.03)",
        border: "1px solid rgba(255,255,255,0.08)",
        borderRadius: 14,
        padding: "24px",
        marginBottom: 14,
        animation: `fadeSlideUp 0.5s ease ${delay}s both`,
        position: "relative",
        overflow: "hidden",
      }}
    >
      <div style={{ position: "absolute", top: 0, left: 0, width: 3, height: "100%", background: color, borderRadius: "3px 0 0 3px" }} />
      <div style={{ display: "flex", alignItems: "flex-start", gap: 14 }}>
        <div
          style={{
            width: 40, height: 40, borderRadius: 10,
            background: "rgba(255,255,255,0.06)",
            display: "flex", alignItems: "center", justifyContent: "center",
            flexShrink: 0, fontSize: 20,
          }}
        >
          {icon}
        </div>
        <div style={{ flex: 1, minWidth: 0 }}>
          <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", marginBottom: 6, flexWrap: "wrap", gap: 6 }}>
            <h3 style={{ margin: 0, fontSize: 15, fontWeight: 700, color: "#fff", fontFamily: "'DM Sans', sans-serif" }}>{title}</h3>
            <span
              style={{
                fontSize: 12, fontWeight: 700, color: "#fff",
                background: "rgba(255,255,255,0.1)",
                padding: "3px 10px", borderRadius: 100,
                fontFamily: "'Space Mono', monospace", whiteSpace: "nowrap",
              }}
            >
              +${savings.toLocaleString()}/mo
            </span>
          </div>
          <p style={{ margin: "0 0 12px", fontSize: 13, color: "#666", lineHeight: 1.5 }}>{description}</p>
          <div style={{ display: "flex", flexDirection: "column", gap: 6 }}>
            {fixes.map((fix, i) => (
              <div key={i} style={{ display: "flex", alignItems: "center", gap: 8, fontSize: 12, color: "#888" }}>
                <span style={{ flexShrink: 0 }}><CheckIcon /></span> {fix}
              </div>
            ))}
          </div>
        </div>
      </div>
    </div>
  );
}

export default function RevenueLeakCalculator() {
  const [revenue, setRevenue] = useState("");
  const [leads, setLeads] = useState("");
  const [closeRate, setCloseRate] = useState("");
  const [calculated, setCalculated] = useState(false);
  const [results, setResults] = useState(null);
  const [showRecs, setShowRecs] = useState(false);

  useEffect(() => {
    if (calculated) {
      const timer = setTimeout(() => setShowRecs(true), 600);
      return () => clearTimeout(timer);
    }
  }, [calculated]);

  function calculate() {
    const rev = parseFloat(revenue) || 0;
    const ld = parseFloat(leads) || 0;
    const cr = parseFloat(closeRate) || 0;
    if (rev <= 0 || ld <= 0 || cr <= 0) return;

    // Ghost Rev exact formula: 21% total leak of monthly revenue
    // Breakdown: 6% slow response, 10% follow-up, 5% onboarding
    const slowResponse = Math.round(rev * 0.06);
    const followUpFail = Math.round(rev * 0.10);
    const onboardingLeak = Math.round(rev * 0.05);
    const totalLeak = slowResponse + followUpFail + onboardingLeak;

    // Equivalent metrics
    const clientsPerMonth = (ld * cr) / 100;
    const revenuePerClient = clientsPerMonth > 0 ? rev / clientsPerMonth : 0;
    const missedClients = revenuePerClient > 0 ? Math.round(totalLeak / revenuePerClient) : 0;
    const lostPerLead = ld > 0 ? Math.round(totalLeak / ld) : 0;

    setResults({ totalLeak, yearly: totalLeak * 12, slowResponse, followUpFail, onboardingLeak, missedClients, lostPerLead });
    setCalculated(true);
    setShowRecs(false);
  }

  function reset() {
    setCalculated(false);
    setResults(null);
    setShowRecs(false);
    setRevenue("");
    setLeads("");
    setCloseRate("");
  }

  const inputStyle = {
    width: "100%", padding: "14px 16px", fontSize: 15,
    fontFamily: "'DM Sans', sans-serif",
    background: "rgba(255,255,255,0.04)",
    border: "1px solid rgba(255,255,255,0.1)",
    borderRadius: 10, color: "#fff", outline: "none",
    transition: "border-color 0.2s, box-shadow 0.2s",
    boxSizing: "border-box",
  };

  const labelStyle = {
    display: "block", fontSize: 12, fontWeight: 600,
    letterSpacing: "0.06em", textTransform: "uppercase",
    color: "#666", marginBottom: 8,
    fontFamily: "'DM Sans', sans-serif",
  };

  const recommendations = results ? [
    {
      icon: "⚡", title: "Speed-to-Lead Automation",
      description: "Leads that wait more than 5 minutes are 10x less likely to close. Your DMs and inbox need instant auto-responses the second someone reaches out.",
      fixes: ["ManyChat / IGdm instant reply triggers", "GHL auto-SMS + email within 60 seconds", "Auto-qualification before human touch"],
      savings: results.slowResponse, color: "#fff",
    },
    {
      icon: "🔁", title: "Follow-Up Pipeline",
      description: "Most revenue isn't lost on the first touch — it's lost when nobody follows up on day 2, 5, and 14. Automated nurture sequences close the leads your team forgets about.",
      fixes: ["GHL multi-step email + SMS nurture", "Zapier/Make webhook re-engagement triggers", "Missed-call text-back automation"],
      savings: results.followUpFail, color: "#ccc",
    },
    {
      icon: "🚀", title: "Onboarding Autopilot",
      description: "Client pays and then... silence? The gap between payment and first interaction is where buyer's remorse and refund requests live.",
      fixes: ["Instant Whop/Discord access on payment", "Automated welcome sequence + next steps", "GHL pipeline stage triggers for team tasks"],
      savings: results.onboardingLeak, color: "#999",
    },
  ] : [];

  return (
    <div style={{ minHeight: "100vh", background: "#000", display: "flex", alignItems: "flex-start", justifyContent: "center", padding: "40px 16px", fontFamily: "'DM Sans', sans-serif" }}>
      <link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Mono:wght@700&display=swap" rel="stylesheet" />
      <style>{`
        @keyframes fadeSlideUp { from { opacity: 0; transform: translateY(12px); } to { opacity: 1; transform: translateY(0); } }
        input:focus { border-color: rgba(255,255,255,0.35) !important; box-shadow: 0 0 0 3px rgba(255,255,255,0.06) !important; }
        input::placeholder { color: #333; }
        input[type=number]::-webkit-inner-spin-button, input[type=number]::-webkit-outer-spin-button { -webkit-appearance: none; margin: 0; }
        input[type=number] { -moz-appearance: textfield; }
        * { box-sizing: border-box; }
      `}</style>

      <div style={{ width: "100%", maxWidth: 520 }}>
        {/* Header */}
        <div style={{ textAlign: "center", marginBottom: 36 }}>
          <div style={{ display: "inline-block", fontSize: 11, fontWeight: 700, letterSpacing: "0.14em", textTransform: "uppercase", color: "#fff", background: "rgba(255,255,255,0.08)", padding: "6px 14px", borderRadius: 100, marginBottom: 18 }}>
            Revenue Leak Calculator
          </div>
          <h1 style={{ fontSize: 26, fontWeight: 700, color: "#fff", lineHeight: 1.3, margin: "0 0 10px", fontFamily: "'Space Mono', monospace" }}>
            How much revenue is your business losing?
          </h1>
          <p style={{ fontSize: 14, color: "#666", lineHeight: 1.6, margin: 0, maxWidth: 440, marginLeft: "auto", marginRight: "auto" }}>
            Most creator businesses lose 10–20% of revenue due to slow lead response, broken onboarding, and missing automation.
          </p>
        </div>

        {/* Calculator Card */}
        <div style={{ background: "rgba(255,255,255,0.02)", border: "1px solid rgba(255,255,255,0.08)", borderRadius: 16, padding: 28 }}>
          {!calculated ? (
            <>
              <div style={{ marginBottom: 18 }}>
                <label style={labelStyle}>Monthly Revenue</label>
                <input type="number" placeholder="e.g. 30000" value={revenue} onChange={(e) => setRevenue(e.target.value)} style={inputStyle} />
              </div>
              <div style={{ marginBottom: 18 }}>
                <label style={labelStyle}>Monthly Leads</label>
                <input type="number" placeholder="e.g. 200" value={leads} onChange={(e) => setLeads(e.target.value)} style={inputStyle} />
              </div>
              <div style={{ marginBottom: 24 }}>
                <label style={labelStyle}>Close Rate (%)</label>
                <input type="number" placeholder="e.g. 15" value={closeRate} onChange={(e) => setCloseRate(e.target.value)} style={inputStyle} />
              </div>
              <button
                onClick={calculate}
                style={{ width: "100%", padding: "16px", fontSize: 15, fontWeight: 700, fontFamily: "'DM Sans', sans-serif", color: "#000", background: "#fff", border: "none", borderRadius: 10, cursor: "pointer", transition: "transform 0.15s, box-shadow 0.15s", letterSpacing: "0.02em" }}
                onMouseOver={(e) => { e.target.style.transform = "translateY(-1px)"; e.target.style.boxShadow = "0 4px 24px rgba(255,255,255,0.12)"; }}
                onMouseOut={(e) => { e.target.style.transform = "translateY(0)"; e.target.style.boxShadow = "none"; }}
              >
                Calculate
              </button>
            </>
          ) : (
            <div style={{ animation: "fadeSlideUp 0.4s ease both" }}>
              {/* Estimated leak */}
              <div style={{ textAlign: "center", marginBottom: 28 }}>
                <div style={{ fontSize: 12, fontWeight: 600, letterSpacing: "0.08em", textTransform: "uppercase", color: "#555", marginBottom: 8 }}>
                  Estimated backend revenue leak
                </div>
                <div style={{ fontSize: 42, fontWeight: 700, color: "#fff", fontFamily: "'Space Mono', monospace", lineHeight: 1.1 }}>
                  <AnimatedNumber value={results.totalLeak} />
                  <span style={{ fontSize: 15, color: "#555", fontWeight: 400 }}> / month</span>
                </div>
                <div style={{ fontSize: 17, color: "#888", marginTop: 4, fontFamily: "'Space Mono', monospace" }}>
                  <AnimatedNumber value={results.yearly} />
                  <span style={{ fontSize: 13, color: "#555" }}> / year</span>
                </div>
                <div style={{ fontSize: 12, color: "#444", marginTop: 8 }}>Based on common backend issues.</div>
              </div>

              <div style={{ height: 1, background: "rgba(255,255,255,0.08)", margin: "0 0 22px" }} />

              {/* Revenue leak breakdown */}
              <div style={{ marginBottom: 24 }}>
                <div style={{ fontSize: 12, fontWeight: 600, letterSpacing: "0.08em", textTransform: "uppercase", color: "#555", marginBottom: 14 }}>
                  Revenue leak breakdown
                </div>
                <BarSegment label="Slow lead response" amount={results.slowResponse} total={results.totalLeak} color="#fff" delay={0.1} />
                <BarSegment label="Follow-up failures" amount={results.followUpFail} total={results.totalLeak} color="#ccc" delay={0.2} />
                <BarSegment label="Weak onboarding" amount={results.onboardingLeak} total={results.totalLeak} color="#888" delay={0.3} />
              </div>

              {/* That's equivalent to */}
              <div style={{ background: "rgba(255,255,255,0.03)", borderRadius: 10, padding: "14px 18px", marginBottom: 22, border: "1px solid rgba(255,255,255,0.06)" }}>
                <div style={{ fontSize: 12, fontWeight: 600, letterSpacing: "0.08em", textTransform: "uppercase", color: "#555", marginBottom: 10 }}>
                  That's equivalent to:
                </div>
                <div style={{ fontSize: 14, color: "#888", marginBottom: 5 }}>
                  ~<span style={{ color: "#fff", fontWeight: 600 }}>{results.missedClients}</span> missed clients per month
                </div>
                <div style={{ fontSize: 14, color: "#888" }}>
                  ~<span style={{ color: "#fff", fontWeight: 600 }}>${results.lostPerLead}</span> lost per lead
                </div>
              </div>

              {/* Additional leak sources detected (locked) */}
              <div style={{ background: "rgba(255,255,255,0.02)", borderRadius: 12, padding: "18px 20px", marginBottom: 22, border: "1px dashed rgba(255,255,255,0.1)" }}>
                <div style={{ fontSize: 12, fontWeight: 600, letterSpacing: "0.08em", textTransform: "uppercase", color: "#555", marginBottom: 12 }}>
                  Additional leak sources detected
                </div>
                {["Funnel drop-offs", "Lead qualification leaks", "Payment friction", "Poor retention"].map((item) => (
                  <div key={item} style={{ display: "flex", alignItems: "center", gap: 10, fontSize: 13, color: "#333", marginBottom: 9, fontWeight: 500 }}>
                    <span style={{ flexShrink: 0 }}><LockIcon /></span> {item}
                  </div>
                ))}
                <div style={{ fontSize: 12, color: "#444", marginTop: 8 }}>Unlock the full backend diagnostic.</div>
              </div>

              <div style={{ height: 1, background: "rgba(255,255,255,0.08)", margin: "0 0 22px" }} />

              {/* Recommended fixes */}
              {showRecs && (
                <div style={{ animation: "fadeSlideUp 0.5s ease both" }}>
                  <div style={{ textAlign: "center", marginBottom: 20 }}>
                    <div style={{ fontSize: 12, fontWeight: 600, letterSpacing: "0.08em", textTransform: "uppercase", color: "#fff", marginBottom: 6 }}>
                      Recommended fixes
                    </div>
                    <h2 style={{ margin: "0 0 4px", fontSize: 19, fontWeight: 700, color: "#fff", fontFamily: "'Space Mono', monospace", lineHeight: 1.3 }}>
                      Here's exactly what's leaking — and how to fix it.
                    </h2>
                    <p style={{ margin: 0, fontSize: 13, color: "#444" }}>Each fix maps directly to a revenue recovery.</p>
                  </div>

                  {recommendations.map((rec, i) => (
                    <RecommendationCard key={i} {...rec} delay={0.15 * (i + 1)} />
                  ))}

                  {/* Total recoverable */}
                  <div style={{ background: "rgba(255,255,255,0.04)", borderRadius: 12, padding: "20px", marginBottom: 20, border: "1px solid rgba(255,255,255,0.12)", textAlign: "center" }}>
                    <div style={{ fontSize: 13, color: "#777", marginBottom: 4 }}>Total recoverable revenue</div>
                    <div style={{ fontSize: 32, fontWeight: 700, color: "#fff", fontFamily: "'Space Mono', monospace" }}>
                      <AnimatedNumber value={results.totalLeak} />
                      <span style={{ fontSize: 14, color: "#555" }}>/mo</span>
                    </div>
                    <div style={{ fontSize: 12, color: "#555", marginTop: 2 }}>with the right backend systems in place</div>
                  </div>
                </div>
              )}

              {/* CTA */}
              <a
                href={BOOKING_URL}
                target="_blank"
                rel="noopener noreferrer"
                style={{ display: "block", width: "100%", padding: "16px", fontSize: 14, fontWeight: 700, fontFamily: "'DM Sans', sans-serif", color: "#000", background: "#fff", border: "none", borderRadius: 10, cursor: "pointer", textAlign: "center", textDecoration: "none", letterSpacing: "0.02em", transition: "transform 0.15s, box-shadow 0.15s" }}
                onMouseOver={(e) => { e.target.style.transform = "translateY(-1px)"; e.target.style.boxShadow = "0 4px 24px rgba(255,255,255,0.12)"; }}
                onMouseOut={(e) => { e.target.style.transform = "translateY(0)"; e.target.style.boxShadow = "none"; }}
              >
                Show me where my ${results.totalLeak.toLocaleString()} leak is coming from
              </a>

              <button
                onClick={reset}
                style={{ display: "block", width: "100%", marginTop: 10, padding: "12px", fontSize: 13, fontWeight: 500, fontFamily: "'DM Sans', sans-serif", color: "#444", background: "transparent", border: "1px solid rgba(255,255,255,0.08)", borderRadius: 10, cursor: "pointer", transition: "color 0.2s" }}
                onMouseOver={(e) => (e.target.style.color = "#888")}
                onMouseOut={(e) => (e.target.style.color = "#444")}
              >
                Recalculate
              </button>
            </div>
          )}
        </div>

        <div style={{ textAlign: "center", marginTop: 20, fontSize: 12, color: "#222" }}>
          JK Acquisition — backend systems for coaches & consultants
        </div>
      </div>
    </div>
  );
}
