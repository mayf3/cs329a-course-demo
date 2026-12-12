# CS329A 课程演示

[观看演示](https://mayf3.github.io/cs329a-course-demo/) · [编辑源文件](https://github.com/mayf3/blog/tree/master/static/cs329a-course-demo) · [本次同步版本](https://github.com/mayf3/blog/tree/e6ad6988aae48ae92c784452dc97bf427f8a38a1/static/cs329a-course-demo)

页面、封面和视频统一在 `blog` 维护。本仓从 `main` 根目录发布 GitHub Pages 兼容副本，保留原网址和 `.nojekyll`。

## 更新与撤回

在相邻的 `blog` 干净检出中选定已合并且通过验证的版本。从本仓干净检出的根目录运行以下命令，使用 Python 3.10 或更高版本。

```sh
(
  set -e
  for file in index.html poster.png cs329a-course-demo-v1.mp4; do
    cp "../blog/static/cs329a-course-demo/$file" .
  done
  python3 -IB ../blog/tools/check_demos.py --mirror cs329a-course-demo .
  git -C ../blog rev-parse HEAD
)
```

核对通过后，用输出的完整提交号更新上方的同步链接，审查差异后一并提交。发布后核对 Pages 的构建提交，再从原网址检查封面、播放和价格说明。校验失败时停止发布。撤回时回退本仓对应的同步变更，按上一版核对文件并复查原网址。
