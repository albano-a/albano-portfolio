<script>
  import ProjectCard from '$lib/components/ProjectCard.svelte';
</script>

<svelte:head>
  <title>Home</title>
</svelte:head>

<section class="mx-auto px-4 max-w-6xl">
  <div class="flex flex-col justify-center px-2 sm:px-4">
    <h1 class="text-5xl sm:text-4xl font-black text-center my-4 font-serif">Albano</h1>
    <p class="text-base sm:text-lg font-semibold text-justify mt-1 mb-4">
      I'm André Albano, a Geophysicist and Software Developer based in Brazil 🇧🇷. My work spans
      seismic inversion, seismic interpretation, AVO analysis, algorithm design, and both web and
      software development. I'm proficient in Python, C/C++, C#, Rust, JavaScript/TypeScript, React,
      and Svelte, as well as Python frameworks like NumPy, PyLops, and PyQt. I'm also experienced
      with Excel, Word, Petrel, and Interactive Petrophysics (IP). Currently, I'm a researcher at
      Fluminense Federal University's GIECAR group (Exploratory Interpretation and Reservoir
      Characterization), where I merge geoscience expertise with advanced computational methods.
    </p>
    <hr />
    <h1 class="text-5xl font-black text-center my-4">Recent Projects</h1>
    <p class="text-base sm:text-lg font-semibold text-justify mt-1 mb-2">
      These are my largest projects. I also have smaller ones, which are explained on the
      <a href="/projects" class="text-primary-500 hover:underline">Projects</a> page.
    </p>

    <div class="grid gap-4 grid-cols-1 md:grid-cols-2 lg:grid-cols-3">
      <ProjectCard
        name={'GeofisicaApp'}
        description={`
		GeofisicaApp is a website built using Streamlit and Python which 
		focuses on offering tools for geophysicists and geologists.
		`}
        date={'March 2025 - Present'}
        link={'https://geofisica.streamlit.app/'}
      />
      <ProjectCard
        name={'GeofisicaHub'}
        description={`
		GeofisicaHub is the platform for geophysicists. It contains books, tools, 
		calculators, all that a geophysicists needs in their workflow.
		`}
        date={'January 2024 - Present'}
        link={'https://geofisicahub.me/'}
      />

      <ProjectCard
        name={'Andromeda'}
        description={`
		Andromeda is a seismic inversion tool developed at GIECAR for Prio S.A., 
		built with PyQt5 and powered by libraries like NumPy, PyLops, and XGBoost.
		`}
        date={'June 2024 - Present'}
        link={'http://gcr.sites.uff.br/'}
      />
    </div>
    <hr />
    <h1 class="text-5xl font-black text-center my-4">Posts</h1>
  </div>
</section>
