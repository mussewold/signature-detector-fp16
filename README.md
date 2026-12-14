
Simple averaging beat the paper's learned fusion. We trained the fusion network on only 160 validation pairs. On those, E1 looked slightly better, so the network learned to trust E1 alone (weight ≈ 0.99) and ignored E2. On test, E2 was actually the stronger expert. A plain average has nothing to learn, so it can't overfit and keeps both views. Learned fusion likely needs much more held-out data.
