def _extract_canny_3ch(self, gray_img):
    edges = cv2.Canny(gray_img, 50, 150, apertureSize=3)
    ch_r = edges

    kernel = np.ones((3, 3), np.uint8)
    ch_g = cv2.dilate(edges, kernel, iterations=1)

    ch_b = gray_img.copy()

    rgb_image = np.stack([ch_r, ch_g, ch_b], axis=-1)
    return rgb_image
