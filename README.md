import React from "react";

// Professor profile React component
// Tailwind CSS utility classes are used for styling.
// Default export a single component suitable for a university website profile page.

export default function ProfessorProfile() {
  return (
    <main className="max-w-4xl mx-auto p-6 md:p-12 font-sans text-gray-800">
      <header className="flex flex-col md:flex-row items-center gap-6 mb-8">
        <div className="w-28 h-28 rounded-full bg-gray-200 flex items-center justify-center text-3xl font-semibold text-gray-600">
          İB
        </div>
        <div className="flex-1">
          <h1 className="text-3xl md:text-4xl font-extrabold">Professor İsmihan Bayramoğlu (Bairamov)</h1>
          <p className="mt-1 text-sm text-gray-600">Professor of Mathematics — Izmir University of Economics</p>
          <div className="mt-3 flex flex-wrap gap-2 text-sm">
            <a href="mailto:ismihan.bayramoglu@ieu.edu.tr" className="px-3 py-1 rounded-full bg-slate-100 hover:bg-slate-200">ismihan.bayramoglu@ieu.edu.tr</a>
            <a href="https://orcid.org/0000-0002-8575-8405" target="_blank" rel="noreferrer" className="px-3 py-1 rounded-full bg-slate-100 hover:bg-slate-200">ORCID</a>
            <a href="https://scholar.google.com/citations?user=hYlaue0AAAAJ&hl=tr" target="_blank" rel="noreferrer" className="px-3 py-1 rounded-full bg-slate-100 hover:bg-slate-200">Google Scholar</a>
            <a href="#publications" className="px-3 py-1 rounded-full bg-slate-100 hover:bg-slate-200">Selected Publications</a>
          </div>
        </div>
      </header>

      <section className="grid md:grid-cols-3 gap-6 mb-8">
        <div className="md:col-span-2 space-y-6">
          <article className="prose max-w-none">
            <h2>Overview</h2>
            <p>
              Professor İsmihan Bayramoğlu (also publishing under the name I. Bairamov) is an internationally
              recognized scholar in <strong>probability theory</strong>, <strong>mathematical statistics</strong>,
              <strong>multivariate analysis</strong>, and <strong>reliability theory</strong>. His work introduced
              important new concepts — including the <em>Bairamov–Kotz local dependence function</em>, the
              system-level <em>mean residual life function</em>, and frameworks for <em>conditional ordering of
              random vectors</em> — which have had long-lasting influence on both theory and applications.
            </p>

            <h3>Research Interests</h3>
            <ul>
              <li>Local dependence and multivariate dependence measures</li>
              <li>Stochastic ordering and conditional ordering of random vectors</li>
              <li>System-level reliability and mean residual life functions</li>
              <li>Order statistics, record values, and characterizations</li>
              <li>Copula methods and dependent structures</li>
              <li>Nonparametric inference and applied stochastic modeling</li>
            </ul>

            <h3>Academic Positions</h3>
            <p>
              Professor Bayramoğlu received his PhD in Probability and Statistics from Kiev University (1988). He
              served at the Institute of Cybernetics and Azerbaijan State University, later joining Ankara
              University in 1993. In 2001 he was a founding figure in establishing the Faculty of Arts and
              Sciences at the Izmir University of Economics, where he is Professor of Mathematics.
            </p>

            <h3>Honors & Awards</h3>
            <ul>
              <li>National science prize (2001)</li>
              <li>RAPS-2019: International conference held in honor of his 60th birthday</li>
            </ul>

            <h3 id="publications">Selected Publications</h3>
            <p>Representative works (chronological selection):</p>
            <ol>
              <li>
                I. Bairamov & S. Kotz (2000) — On local dependence function for multivariate distributions. New
                Trends in Probability and Statistics.
              </li>
              <li>
                I. Bairamov, S. Kotz & T. J. Kozubowski (2003) — A new measure of linear local dependence. <em>Statistics</em>.
              </li>
              <li>
                I. Bairamov et al. (2002) — System-level mean residual life function. <em>Journal of Applied Statistical Sciences</em>.
              </li>
              <li>
                I. Bayramoğlu (2006) — Conditional ordering of multivariate random vectors. <em>Journal of Multivariate Analysis</em>.
              </li>
              <li>
                Various papers on ordering of random vectors, copulas, order statistics, and reliability theory
                (multiple journals including IEEE Transactions on Reliability).
              </li>
            </ol>

            <h3>Mentorship & Service</h3>
            <p>
              Professor Bayramoğlu has supervised more than 20 doctoral students and served on editorial boards
              of several international journals. He has organized and chaired numerous international conferences,
              contributing substantially to the global probability and statistics community.
            </p>

            <h3>Personal & Outreach</h3>
            <p>
              Outside mathematics, Professor Bayramoğlu has broad interests in music, literature, poetry, and
              sports. He is known as a supportive mentor and a generous collaborator.
            </p>
          </article>
        </div>

        <aside className="space-y-6 md:col-span-1">
          <div className="p-4 rounded-2xl shadow-sm bg-white">
            <h4 className="font-semibold">Quick Facts</h4>
            <dl className="mt-3 text-sm text-gray-700">
              <div className="flex justify-between py-1 border-b border-gray-100">
                <dt>PhD</dt>
                <dd>Kiev University, 1988</dd>
              </div>
              <div className="flex justify-between py-1 border-b border-gray-100">
                <dt>Current Role</dt>
                <dd>Professor of Mathematics, Izmir University of Economics</dd>
              </div>
              <div className="flex justify-between py-1 border-b border-gray-100">
                <dt>Publications</dt>
                <dd>90+ articles</dd>
              </div>
              <div className="flex justify-between py-1">
                <dt>Supervision</dt>
                <dd>20+ PhD students</dd>
              </div>
            </dl>
          </div>

          <div className="p-4 rounded-2xl shadow-sm bg-white">
            <h4 className="font-semibold">Contact & Profiles</h4>
            <ul className="mt-2 text-sm space-y-2">
              <li><a href="mailto:ismihan.bayramoglu@ieu.edu.tr" className="block">ismihan.bayramoglu@ieu.edu.tr</a></li>
              <li><a href="https://orcid.org/0000-0002-8575-8405" target="_blank" rel="noreferrer">ORCID</a></li>
              <li><a href="https://scholar.google.com/citations?user=hYlaue0AAAAJ&hl=tr" target="_blank" rel="noreferrer">Google Scholar</a></li>
              <li><a href="#publications">Selected publications (this page)</a></li>
            </ul>
          </div>

          <div className="p-4 rounded-2xl shadow-sm bg-white">
            <h4 className="font-semibold">Downloads</h4>
            <div className="mt-3 flex flex-col gap-2">
              <a href="#" className="text-sm inline-block px-4 py-2 rounded-lg border border-gray-200">Download CV (PDF)</a>
              <a href="#" className="text-sm inline-block px-4 py-2 rounded-lg border border-gray-200">Full Publication List</a>
            </div>
          </div>
        </aside>
      </section>

      <section className="mt-8">
        <h2>Full Biography</h2>
        <div className="mt-3 prose max-w-none">
          <p>
            Professor İsmihan Bayramoğlu (Bairamov) was born in Azerbaijan and completed his undergraduate
            studies at the Faculty of Applied Mathematics, Azerbaijan State University. He earned his PhD in
            Probability and Statistics from Kiev University in 1988. He worked at the Institute of Cybernetics
            and Azerbaijan State University before joining Ankara University in 1993. In 2001 he was a founding
            figure at the Izmir University of Economics, where he established the Faculty of Arts and Sciences
            and continues as Professor of Mathematics.
          </p>

          <p>
            His scientific work is known for both theoretical depth and practical relevance. Key innovations include
            the development of pointwise local dependence measures (Bairamov–Kotz local dependence), the
            conceptualization of system-level mean residual life functions, and foundational contributions to
            stochastic ordering of multivariate random vectors. His research spans over 90 peer-reviewed articles,
            and he has played a major role in mentoring the next generation of probabilists and statisticians.
          </p>

          <p>
            Professor Bayramoğlu has been actively involved in the international community through editorial service,
            conference organization, and collaborative research across Europe and beyond. The RAPS-2019 conference
            celebrating his 60th birthday is one of several recognitions of his international standing.
          </p>
        </div>
      </section>

      <footer className="mt-12 pt-6 border-t text-sm text-gray-600 flex flex-col md:flex-row md:justify-between">
        <div>© {new Date().getFullYear()} Professor İsmihan Bayramoğlu — Academic Profile</div>
        <div className="mt-3 md:mt-0">Page designed for university profile and conference materials.</div>
      </footer>
    </main>
  );
}
