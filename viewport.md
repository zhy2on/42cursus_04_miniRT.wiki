``` c
void	set_cam(t_scene *scene, t_cam *cam)
{
	double	vp[2];
	t_vec3	w;
	t_vec3	u;
	t_vec3	v;

	vp[1] = 2 * tan(cam->fov / 2 * M_PI / 180);
	vp[0] = vp[1] * (double)scene->xres / scene->yres;
	w = normalize(vscale(cam->nv, -1));
	set_uv_axis(w, &u, &v);
	cam->hor = vscale(u, vp[0]);
	cam->ver = vscale(v, vp[1]);
	cam->llc = vsub(cam->o, vscale(cam->hor, 0.5));
	cam->llc = vsub(cam->llc, vscale(cam->ver, 0.5));
	cam->llc = vsub(cam->llc, w);
}
```
miniRT에서는 camera의 ``위치``와 카메라가 보는 방향을 나타낼 ``normal vector``, 화각 ``fov``를 받는다.


fov를 이용해 먼저 viewport를 설정해주게 되는데, 

viewport의 height는 입력받은 ``fov값 / 2`` 의 ``tangent``값을 ``2 곱해준`` 길이가 된다.

(tangent 그래프가 2/π 를 기준으로 변해 2로 나눈 값을 다시 2 곱해주는 식으로 사용하는 것 같다. 
파싱할 때도 0~180 사이 값만 받을 수 있게 해주었다.)  


C언어의 tan 함수는 라디안 값을 인자로 사용하기 때문에 π/180 을 곱해주었다.


![](https://velog.velcdn.com/images/zhy2on/post/45f7eec8-f604-491e-acfc-b0e054c1d7be/image.png)

 viewport의 width는 height에 화면 비율만큼 곱해 구해준다.