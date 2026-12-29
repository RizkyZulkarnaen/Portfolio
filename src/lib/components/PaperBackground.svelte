<!-- Minimal warm paper background -->
<div
	class="pointer-events-none fixed inset-0 z-0 overflow-hidden bg-paper select-none"
	aria-hidden="true"
>
	<!-- Faint technical grid -->
	<div
		class="absolute inset-0 bg-[linear-gradient(to_right,rgba(20,20,20,0.045)_1px,transparent_1px),linear-gradient(to_bottom,rgba(20,20,20,0.03)_1px,transparent_1px)] [background-size:64px_64px]"
	></div>

	<!-- Soft warm glow on the right -->
	<div
		class="absolute top-[18%] -right-[12%] h-[42rem] w-[42rem] rounded-full bg-[radial-gradient(circle,rgba(214,207,190,0.55)_0%,rgba(214,207,190,0.2)_45%,transparent_72%)] blur-2xl"
	></div>

	<!-- Subtle paper grain -->
	<svg class="absolute inset-0 h-full w-full opacity-[0.035] mix-blend-multiply" aria-hidden="true">
		<filter id="paper-grain">
			<feTurbulence type="fractalNoise" baseFrequency="0.9" numOctaves="2" stitchTiles="stitch" />
			<feColorMatrix type="saturate" values="0" />
		</filter>
		<rect width="100%" height="100%" filter="url(#paper-grain)" />
	</svg>
</div>
