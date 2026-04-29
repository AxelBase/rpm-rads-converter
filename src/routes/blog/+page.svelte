<script lang="ts">
  import { base } from '$app/paths';
  import { fly, fade } from 'svelte/transition';

  const posts = [
    { 
      href: '/blog/posts/post1', 
      title: 'Why RPM to rad/s Conversion Matters in Real-World Systems', 
      description: 'Understand how rotational speed units affect calculations in motors, turbines, and mechanical systems where precision directly impacts performance.',
      category: 'Engineering' 
    },
    { 
      href: '/blog/posts/post2', 
      title: 'The Mathematical Relationship Between RPM and Angular Velocity', 
      description: 'A clear breakdown of how revolutions per minute translate into radians per second and why π plays a central role in the conversion.',
      category: 'Math'
    },
    { 
      href: '/blog/posts/post3', 
      title: 'How Live Bidirectional Conversion Ensures Consistent Results', 
      description: 'Explore how instant updates in both directions prevent discrepancies and maintain accuracy when switching between RPM and rad/s.',
      category: 'Tech'
    },
    { 
      href: '/blog/posts/post4', 
      title: 'Why 5 Decimal Precision Is Enough for Most Applications', 
      description: 'Learn when five-decimal accuracy is sufficient and how it balances readability with the precision required in engineering calculations.',
      category: 'Precision'
    },
    { 
      href: '/blog/posts/post5', 
      title: 'Applications of Angular Velocity in Engineering and Physics', 
      description: 'From rotating shafts to orbital motion, discover where rad/s is preferred and how it simplifies advanced calculations.',
      category: 'Physics'
    },
    { 
      href: '/blog/posts/post6', 
      title: 'Avoiding Rounding Errors in Repeated Conversions', 
      description: 'See how small rounding differences can accumulate and why consistent formulas help maintain stable results over multiple calculations.',
      category: 'Math'
    },
    { 
      href: '/blog/posts/post7', 
      title: 'Best Practices for Working with Rotational Speed Units', 
      description: 'Practical tips for ensuring accurate and reliable conversions when dealing with RPM and rad/s in everyday scenarios.',
      category: 'Guides'
    }
  ];
</script>

<svelte:head>
  <title>Blog | RPM Conversion Insights</title>
  <meta name="description" content="Technical insights and practical guides on RPM to rad/s conversion, angular velocity, and precision handling." />
</svelte:head>

<div class="blog-wrapper">
  <div class="container py-5">
    <header class="blog-header text-center" in:fade={{ duration: 800 }}>
      <span class="badge-accent mb-3">Knowledge Hub</span>
      <h1 class="display-4 fw-bold mb-3" style="color: var(--brand-green)">
        Rotational Speed Insights
      </h1>
      <p class="subtitle lead text-muted mx-auto" style="max-width: 650px;">
        Technical explanations and practical guidance for accurate RPM and rad/s conversion.
      </p>
    </header>

    <div class="posts-grid">
      {#each posts as post, i}
        <div in:fly={{ y: 20, duration: 600, delay: i * 100 }}>
          <a href="{base}{post.href}" class="card post-card h-100 text-decoration-none">
            <div class="card-body d-flex flex-column p-4">
              <div class="d-flex justify-content-between align-items-center mb-3">
                <span class="post-category">{post.category}</span>
                <span class="dot"></span>
              </div>
              <h2 class="post-title">{post.title}</h2>
              <p class="post-description flex-grow-1">{post.description}</p>
              <div class="read-more-group">
                <span class="read-more">Read Article</span>
                <span class="arrow">→</span>
              </div>
            </div>
          </a>
        </div>
      {/each}
    </div>
  </div>
</div>

<style>
  .blog-wrapper {
    background: linear-gradient(180deg, #f0fdf4 0%, #fafafa 300px);
    min-height: 100vh;
  }

  .blog-header {
    margin-bottom: 5rem;
    padding-top: 2rem;
  }

  .badge-accent {
    display: inline-block;
    background: rgba(25, 135, 84, 0.1);
    color: var(--brand-green);
    padding: 6px 16px;
    border-radius: 50px;
    font-weight: 700;
    font-size: 0.75rem;
    text-transform: uppercase;
    letter-spacing: 1px;
  }

  .posts-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(340px, 1fr));
    gap: 2rem;
  }

  .post-card {
    border: 1px solid rgba(25, 135, 84, 0.05);
    border-radius: 28px;
    background: white;
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.03);
    transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
    overflow: hidden;
  }

  .post-card:hover {
    transform: translateY(-10px);
    box-shadow: 0 20px 40px rgba(25, 135, 84, 0.1);
    border-color: rgba(25, 135, 84, 0.2);
  }

  .post-category {
    font-size: 0.7rem;
    font-weight: 800;
    color: var(--brand-green);
    text-transform: uppercase;
    letter-spacing: 0.5px;
  }

  .dot {
    height: 6px;
    width: 6px;
    background-color: var(--brand-green);
    border-radius: 50%;
    opacity: 0.3;
  }

  .post-title {
    font-size: 1.4rem;
    font-weight: 700;
    color: #1a1a1a;
    margin-bottom: 1rem;
    line-height: 1.3;
    transition: color 0.3s;
  }

  .post-card:hover .post-title {
    color: var(--brand-green);
  }

  .post-description {
    color: #666;
    font-size: 0.95rem;
    line-height: 1.6;
    margin-bottom: 1.5rem;
  }

  .read-more-group {
    display: flex;
    align-items: center;
    gap: 8px;
    margin-top: auto;
  }

  .read-more {
    font-weight: 700;
    color: var(--brand-green);
    font-size: 0.9rem;
  }

  .arrow {
    color: var(--brand-green);
    transition: transform 0.3s ease;
  }

  .post-card:hover .arrow {
    transform: translateX(5px);
  }

  @media (max-width: 768px) {
    .posts-grid {
      grid-template-columns: 1fr;
    }
  }
</style>