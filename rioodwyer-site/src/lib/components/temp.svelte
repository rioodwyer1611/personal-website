.lines::after {
    content: '';
    position: absolute;
    left: 0;
    right: 0;
    top: -25vh;
    height: 25vh;
    background: linear-gradient(to bottom, transparent, rgb(92 242 176 / 0.07), transparent);
    animation: roll 8s linear infinite;
}

@keyframes roll {
    to {
        transform: translateY(150vh);
    }
}


@media (prefers-reduced-motion: reduce) {
    .lines::after {
        animation: none;
    }
}