# 1. OpenGL로 회전하는 삼각형을 만드시오.
```
#include <windows.h>
#include <GL/gl.h>
#include <GL/glu.h>

#pragma comment(lib, "opengl32.lib")
#pragma comment(lib, "glu32.lib")

// 현재 창의 해상도를 저장할 전역 변수
int g_screenWidth = 800;
int g_screenHeight = 600;

// 카메라 비율을 설정하는 함수
void SetupProjection(int width, int height) {
    if (height == 0) height = 1;

    glViewport(0, 0, width, height);

    glMatrixMode(GL_PROJECTION);
    glLoadIdentity();

    // 창의 종횡비 계산
    float aspect = (float)width / (float)height;

    // 비율에 따라 카메라 영역 조정 (정삼각형 모양 유지 핵심!)
    if (width >= height) {
        // 가로가 더 길면 가로 영역을 늘림
        glOrtho(-1.0 * aspect, 1.0 * aspect, -1.0, 1.0, -1.0, 1.0);
    }
    else {
        // 세로가 더 길면 세로 영역을 늘림
        glOrtho(-1.0, 1.0, -1.0 / aspect, 1.0 / aspect, -1.0, 1.0);
    }
    glMatrixMode(GL_MODELVIEW);
}

LRESULT CALLBACK WndProc(HWND hWnd, UINT msg, WPARAM wParam, LPARAM lParam) {
    switch (msg) {
    case WM_SIZE: {
        // 창 크기가 변경될 때 해상도 업데이트 및 투영 행렬 재설정
        g_screenWidth = LOWORD(lParam);
        g_screenHeight = HIWORD(lParam);
        SetupProjection(g_screenWidth, g_screenHeight);
        return 0;
    }
    case WM_DESTROY:
        PostQuitMessage(0);
        return 0;
    }
    return DefWindowProcW(hWnd, msg, wParam, lParam);
}

void DrawTriangle(float angle) {
    glClear(GL_COLOR_BUFFER_BIT);
    glLoadIdentity();
    glRotatef(angle, 0.0f, 0.0f, 1.0f);

    glBegin(GL_TRIANGLES);
    // 무게중심이 (0,0)인 정삼각형 좌표
    glColor3f(1.0f, 0.0f, 0.0f); glVertex2f(0.0f, 0.5774f);    // 위
    glColor3f(0.0f, 1.0f, 0.0f); glVertex2f(-0.5f, -0.2887f);  // 왼쪽 아래
    glColor3f(0.0f, 0.0f, 1.0f); glVertex2f(0.5f, -0.2887f);   // 오른쪽 아래
    glEnd();
}

int WINAPI WinMain(HINSTANCE hInstance, HINSTANCE, LPSTR, int) {
    WNDCLASSW wc{};
    wc.lpfnWndProc = WndProc;
    wc.hInstance = hInstance;
    wc.lpszClassName = L"OpenGLWindow";
    RegisterClassW(&wc);

    // 실제 클라이언트 영역이 800x600이 되도록 창 크기 조정
    RECT wr = { 0, 0, g_screenWidth, g_screenHeight };
    AdjustWindowRect(&wr, WS_OVERLAPPEDWINDOW, FALSE);

    HWND hWnd = CreateWindowW(
        wc.lpszClassName,
        L"OpenGL Rotating Equilateral Triangle",
        WS_OVERLAPPEDWINDOW | WS_VISIBLE,
        100, 100, wr.right - wr.left, wr.bottom - wr.top,
        nullptr, nullptr, hInstance, nullptr
    );

    HDC hdc = GetDC(hWnd);

    PIXELFORMATDESCRIPTOR pfd{};
    pfd.nSize = sizeof(pfd);
    pfd.nVersion = 1;
    pfd.dwFlags = PFD_DRAW_TO_WINDOW | PFD_SUPPORT_OPENGL | PFD_DOUBLEBUFFER;
    pfd.iPixelType = PFD_TYPE_RGBA;
    pfd.cColorBits = 32;
    pfd.cDepthBits = 24;

    int pf = ChoosePixelFormat(hdc, &pfd);
    SetPixelFormat(hdc, pf, &pfd);

    HGLRC hrc = wglCreateContext(hdc);
    wglMakeCurrent(hdc, hrc);

    // 초기 투영 행렬 설정
    SetupProjection(g_screenWidth, g_screenHeight);

    float angle = 0.0f;
    MSG msg{};

    while (msg.message != WM_QUIT) {
        if (PeekMessageW(&msg, nullptr, 0, 0, PM_REMOVE)) {
            TranslateMessage(&msg);
            DispatchMessageW(&msg);
        }
        else {
            DrawTriangle(angle);
            SwapBuffers(hdc);

            angle += 1.5f;
            if (angle >= 360.0f) angle -= 360.0f;

            Sleep(16); // CPU 점유율 낮춤
        }
    }

    wglMakeCurrent(nullptr, nullptr);
    wglDeleteContext(hrc);
    ReleaseDC(hWnd, hdc);
    return 0;
}
```
<img width="1486" height="960" alt="01" src="https://github.com/user-attachments/assets/9543cc51-15c2-49e4-8f69-9c1620402674" />

---

# 2. DirectX12를 활용하여 회전하는 삼각형을 만드시오.
```
#include <windows.h>
#include <d3d12.h>
#include <dxgi1_4.h>
#include <d3dcompiler.h>
#include <math.h>

#pragma comment(lib, "d3d12.lib")
#pragma comment(lib, "dxgi.lib")
#pragma comment(lib, "d3dcompiler.lib")
#pragma comment(lib, "user32.lib")

// 전역 변수 압축
ID3D12Device* dev; ID3D12CommandQueue* cq; IDXGISwapChain3* sc;
ID3D12DescriptorHeap* rtvH; ID3D12Resource* rt[2], * vb;
ID3D12CommandAllocator* ca; ID3D12GraphicsCommandList* cl;
ID3D12RootSignature* rs; ID3D12PipelineState* pso; D3D12_VERTEX_BUFFER_VIEW vbV;
HANDLE ev; ID3D12Fence* fnc; UINT64 fv = 0; UINT rtvSz;

// 회전 기능 구현을 위한 Root Parameter 정의용 구조체
struct CB { float angle; float padding[3]; };
ID3D12Resource* cb; void* cbMapped; float angle = 0.0f;

void Init(HWND hw) {
    // 1. 디바이스 & 큐 생성
    D3D12CreateDevice(0, D3D_FEATURE_LEVEL_11_0, __uuidof(ID3D12Device), (void**)&dev);
    D3D12_COMMAND_QUEUE_DESC qd = { D3D12_COMMAND_LIST_TYPE_DIRECT };
    dev->CreateCommandQueue(&qd, __uuidof(ID3D12CommandQueue), (void**)&cq);

    // 2. 스왑체인 생성
    DXGI_SWAP_CHAIN_DESC sd = { {800,600,{60,1},DXGI_FORMAT_R8G8B8A8_UNORM},{1,0},32,2,hw,1,DXGI_SWAP_EFFECT_FLIP_DISCARD };
    IDXGIFactory4* f; CreateDXGIFactory1(__uuidof(IDXGIFactory4), (void**)&f);
    IDXGISwapChain* tempSc; f->CreateSwapChain(cq, &sd, &tempSc); tempSc->QueryInterface(__uuidof(IDXGISwapChain3), (void**)&sc); tempSc->Release();

    // 3. RTV 디스크립터 힙 및 뷰 생성
    D3D12_DESCRIPTOR_HEAP_DESC hd = { D3D12_DESCRIPTOR_HEAP_TYPE_RTV, 2 };
    dev->CreateDescriptorHeap(&hd, __uuidof(ID3D12DescriptorHeap), (void**)&rtvH);
    rtvSz = dev->GetDescriptorHandleIncrementSize(D3D12_DESCRIPTOR_HEAP_TYPE_RTV);
    D3D12_CPU_DESCRIPTOR_HANDLE h = rtvH->GetCPUDescriptorHandleForHeapStart();
    for (int i = 0; i < 2; i++) {
        sc->GetBuffer(i, __uuidof(ID3D12Resource), (void**)&rt[i]);
        dev->CreateRenderTargetView(rt[i], 0, h); h.ptr += rtvSz;
    }

    // 4. 루트 시그니처 생성 (상수 버퍼 CBV 1개 추가)
    D3D12_ROOT_PARAMETER rp = {};
    rp.ParameterType = D3D12_ROOT_PARAMETER_TYPE_CBV;
    rp.Descriptor.ShaderRegister = 0;
    D3D12_ROOT_SIGNATURE_DESC rd = { 1, &rp, 0, 0, D3D12_ROOT_SIGNATURE_FLAG_ALLOW_INPUT_ASSEMBLER_INPUT_LAYOUT };
    ID3DBlob* rb; D3D12SerializeRootSignature(&rd, D3D_ROOT_SIGNATURE_VERSION_1, &rb, 0);
    dev->CreateRootSignature(0, rb->GetBufferPointer(), rb->GetBufferSize(), __uuidof(ID3D12RootSignature), (void**)&rs);

    // 5. 인라인 HLSL 셰이더 코드 (종횡비 보정 및 회전 행렬 연산 포함)
    const char* shaderCode =
        "cbuffer CB : register(b0) { float angle; };"
        "struct V2P { float4 p : SV_POSITION; float4 c : COLOR; };"
        "V2P VS(float4 p : POSITION, float4 c : COLOR) {"
        "   V2P o;"
        "   float2 r;"
        "   r.x = p.x * cos(angle) - p.y * sin(angle);"
        "   r.y = p.x * sin(angle) + p.y * cos(angle);"
        "   r.x *= (600.0f / 800.0f);" // 찌그러짐 보정
        "   o.p = float4(r, 0.0f, 1.0f);"
        "   o.c = c;"
        "   return o;"
        "}"
        "float4 PS(V2P i) : SV_TARGET { return i.c; }";

    // 6. 셰이더 컴파일 및 PSO 생성
    ID3DBlob* vs, * ps;
    D3DCompile(shaderCode, strlen(shaderCode), 0, 0, 0, "VS", "vs_5_0", 0, 0, &vs, 0);
    D3DCompile(shaderCode, strlen(shaderCode), 0, 0, 0, "PS", "ps_5_0", 0, 0, &ps, 0);
    D3D12_INPUT_ELEMENT_DESC ied[] = { {"POSITION",0,DXGI_FORMAT_R32G32B32_FLOAT,0,0,D3D12_INPUT_CLASSIFICATION_PER_VERTEX_DATA,0},{"COLOR",0,DXGI_FORMAT_R32G32B32A32_FLOAT,0,12,D3D12_INPUT_CLASSIFICATION_PER_VERTEX_DATA,0} };

    D3D12_GRAPHICS_PIPELINE_STATE_DESC pd = {};
    pd.pRootSignature = rs; pd.VS = { vs->GetBufferPointer(), vs->GetBufferSize() }; pd.PS = { ps->GetBufferPointer(), ps->GetBufferSize() };
    pd.InputLayout = { ied, 2 }; pd.RasterizerState.FillMode = D3D12_FILL_MODE_SOLID; pd.RasterizerState.CullMode = D3D12_CULL_MODE_NONE;
    pd.BlendState.RenderTarget[0].RenderTargetWriteMask = 15; pd.SampleMask = -1;
    pd.PrimitiveTopologyType = D3D12_PRIMITIVE_TOPOLOGY_TYPE_TRIANGLE; pd.NumRenderTargets = 1;
    pd.RTVFormats[0] = DXGI_FORMAT_R8G8B8A8_UNORM; pd.SampleDesc.Count = 1;
    dev->CreateGraphicsPipelineState(&pd, __uuidof(ID3D12PipelineState), (void**)&pso);

    // 7. 커맨드 리스트 생성
    dev->CreateCommandAllocator(D3D12_COMMAND_LIST_TYPE_DIRECT, __uuidof(ID3D12CommandAllocator), (void**)&ca);
    dev->CreateCommandList(0, D3D12_COMMAND_LIST_TYPE_DIRECT, ca, pso, __uuidof(ID3D12GraphicsCommandList), (void**)&cl); cl->Close();

    // 8. 완벽한 정삼각형 비율 정점 데이터 업로드 (무게중심 0,0)
    float vertices[] = {
         0.0f,  0.5774f, 0.0f,  1,0,0,1,  // 위 (빨강)
        -0.5f, -0.2887f, 0.0f,  0,1,0,1,  // 왼쪽 아래 (초록)
         0.5f, -0.2887f, 0.0f,  0,0,1,1   // 오른쪽 아래 (파랑)
    };
    D3D12_HEAP_PROPERTIES hp = { D3D12_HEAP_TYPE_UPLOAD };
    D3D12_RESOURCE_DESC res = { D3D12_RESOURCE_DIMENSION_BUFFER,0,sizeof(vertices),1,1,1,DXGI_FORMAT_UNKNOWN,{1,0},D3D12_TEXTURE_LAYOUT_ROW_MAJOR };
    dev->CreateCommittedResource(&hp, D3D12_HEAP_FLAG_NONE, &res, D3D12_RESOURCE_STATE_GENERIC_READ, 0, __uuidof(ID3D12Resource), (void**)&vb);
    void* p; vb->Map(0, 0, &p); memcpy(p, vertices, sizeof(vertices)); vb->Unmap(0, 0);
    vbV = { vb->GetGPUVirtualAddress(), (UINT)sizeof(vertices), 28 };

    // 9. 상수 버퍼 생성 및 맵 (각도 전달용)
    D3D12_RESOURCE_DESC cbRes = { D3D12_RESOURCE_DIMENSION_BUFFER,0,256,1,1,1,DXGI_FORMAT_UNKNOWN,{1,0},D3D12_TEXTURE_LAYOUT_ROW_MAJOR };
    dev->CreateCommittedResource(&hp, D3D12_HEAP_FLAG_NONE, &cbRes, D3D12_RESOURCE_STATE_GENERIC_READ, 0, __uuidof(ID3D12Resource), (void**)&cb);
    cb->Map(0, 0, &cbMapped);

    // 10. 동기화 객체
    dev->CreateFence(0, D3D12_FENCE_FLAG_NONE, __uuidof(ID3D12Fence), (void**)&fnc); ev = CreateEvent(0, 0, 0, 0);
}

// 매 프레임 호출될 렌더링 함수
void Render() {
    // 각도 업데이트 및 상수 버퍼에 복사
    angle += 0.02f;
    CB cbData = { angle };
    memcpy(cbMapped, &cbData, sizeof(cbData));

    ca->Reset();
    cl->Reset(ca, pso);

    UINT idx = sc->GetCurrentBackBufferIndex();

    // 자원 배리어: Present -> RenderTarget
    D3D12_RESOURCE_BARRIER b1 = { D3D12_RESOURCE_BARRIER_TYPE_TRANSITION };
    b1.Transition.pResource = rt[idx]; b1.Transition.StateBefore = D3D12_RESOURCE_STATE_PRESENT; b1.Transition.StateAfter = D3D12_RESOURCE_STATE_RENDER_TARGET;
    cl->ResourceBarrier(1, &b1);

    D3D12_CPU_DESCRIPTOR_HANDLE rtvHnd = rtvH->GetCPUDescriptorHandleForHeapStart();
    rtvHnd.ptr += idx * rtvSz;
    cl->OMSetRenderTargets(1, &rtvHnd, FALSE, NULL);

    const float clearColor[] = { 0.1f, 0.1f, 0.15f, 1.0f };
    cl->ClearRenderTargetView(rtvHnd, clearColor, 0, NULL);

    // 파이프라인 상태 조립 및 그리기
    D3D12_VIEWPORT vp = { 0.0f, 0.0f, 800.0f, 600.0f, 0.0f, 1.0f };
    D3D12_RECT rc = { 0, 0, 800, 600 };
    cl->RSSetViewports(1, &vp);
    cl->RSSetScissorRects(1, &rc);
    cl->SetGraphicsRootSignature(rs);
    cl->SetGraphicsRootConstantBufferView(0, cb->GetGPUVirtualAddress()); // 상수 버퍼 바인딩
    cl->IASetPrimitiveTopology(D3D_PRIMITIVE_TOPOLOGY_TRIANGLELIST);
    cl->IASetVertexBuffers(0, 1, &vbV);
    cl->DrawInstanced(3, 1, 0, 0);

    // 자원 배리어: RenderTarget -> Present
    D3D12_RESOURCE_BARRIER b2 = { D3D12_RESOURCE_BARRIER_TYPE_TRANSITION };
    b2.Transition.pResource = rt[idx]; b2.Transition.StateBefore = D3D12_RESOURCE_STATE_RENDER_TARGET; b2.Transition.StateAfter = D3D12_RESOURCE_STATE_PRESENT;
    cl->ResourceBarrier(1, &b2);
    cl->Close();

    ID3D12CommandList* lists[] = { cl };
    cq->ExecuteCommandLists(1, lists);
    sc->Present(1, 0);

    // Fence 동기화 대기
    UINT64 fence = ++fv;
    cq->Signal(fnc, fence);
    if (fnc->GetCompletedValue() < fence) {
        fnc->SetEventOnCompletion(fence, ev);
        WaitForSingleObject(ev, INFINITE);
    }
}

// Win32 보일러플레이트 추가
LRESULT CALLBACK WndProc(HWND hWnd, UINT msg, WPARAM wp, LPARAM lp) {
    if (msg == WM_DESTROY) { PostQuitMessage(0); return 0; }
    return DefWindowProc(hWnd, msg, wp, lp);
}

int WINAPI WinMain(HINSTANCE h, HINSTANCE, LPSTR, int) {
    WNDCLASSW wc = { 0, WndProc, 0, 0, h, 0, 0, 0, 0, L"DX12" }; RegisterClassW(&wc);
    RECT r = { 0,0,800,600 }; AdjustWindowRect(&r, WS_OVERLAPPEDWINDOW, FALSE);
    HWND hwnd = CreateWindowW(L"DX12", L"DX12 Rainbow Triangle", WS_OVERLAPPEDWINDOW | WS_VISIBLE, 100, 100, r.right - r.left, r.bottom - r.top, 0, 0, h, 0);

    Init(hwnd);

    MSG msg = {};
    while (msg.message != WM_QUIT) {
        if (PeekMessage(&msg, 0, 0, 0, PM_REMOVE)) {
            TranslateMessage(&msg); DispatchMessage(&msg);
        }
        else {
            Render();
            Sleep(16); // CPU 과점유 방지 (약 60FPS 제한)
        }
    }
    return 0;
}
```
<img width="1475" height="1022" alt="02" src="https://github.com/user-attachments/assets/a9528a18-8754-4706-ab77-da614e07bdc9" />

---

# 3. Three.js를 활용하여 회전하는 삼각형을 만드시오.
```
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Three.js Rotating Rainbow Triangle</title>
    <style>
        body {
            margin: 0;
            overflow: hidden;
            background-color: #0d0d14; /* 어두운 배경 */
        }
        canvas {
            display: block;
        }
    </style>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
</head>
<body>

    <script>
        // 1. 씬(Scene) 생성 - 오브젝트들이 배치될 공간
        const scene = new THREE.Scene();

        // 2. 카메라(Camera) 설정 - 가로세로 비율(Aspect Ratio)을 반영한 직교 카메라(OrthographicCamera)
        const aspect = window.innerWidth / window.innerHeight;
        const camera = new THREE.OrthographicCamera(-aspect, aspect, 1, -1, 0.1, 10);
        camera.position.z = 1; // 카메라를 앞쪽에 배치

        // 3. 렌더러(Renderer) 생성 및 설정
        const renderer = new THREE.WebGLRenderer({ antialias: true });
        renderer.setSize(window.innerWidth, window.innerHeight);
        document.body.appendChild(renderer.domElement);

        // 4. 완벽한 비율의 정삼각형 기하구조(Geometry) 정의 (무게중심 0,0)
        const geometry = new THREE.BufferGeometry();
        
        // 정삼각형 정점 좌표 (외심/무게중심을 0,0에 일치시킴)
        const vertices = new Float32Array([
             0.0,  0.5774, 0.0,  // 위쪽 꼭짓점
            -0.5, -0.2887, 0.0,  // 왼쪽 아래 꼭짓점
             0.5, -0.2887, 0.0   // 오른쪽 아래 꼭짓점
        ]);

        // 무지개 색상 정의 (정점마다 빨강, 초록, 파랑 배정)
        const colors = new Float32Array([
            1.0, 0.0, 0.0,  // 위쪽 (빨강)
            0.0, 1.0, 0.0,  // 왼쪽 아래 (초록)
            0.0, 0.0, 1.0   // 오른쪽 아래 (파랑)
        ]);

        // 기하구조에 좌표와 색상 속성 부여
        geometry.setAttribute('position', new THREE.BufferAttribute(vertices, 3));
        geometry.setAttribute('color', new THREE.BufferAttribute(colors, 3));

        // 5. 재질(Material) 설정
        // 정점 색상이 부드럽게 보간되도록 vertexColors 속성을 활성화하고, 2D이므로 양면 모두 랜더링합니다.
        const material = new THREE.MeshBasicMaterial({
            vertexColors: true,
            side: THREE.DoubleSide
        });

        // 6. 메쉬(Mesh) 생성 및 씬에 추가
        const triangle = new THREE.Mesh(geometry, material);
        scene.add(triangle);

        // 7. 애니메이션 및 렌더링 루프
        function animate() {
            requestAnimationFrame(animate);

            // Z축을 기준으로 정삼각형을 제자리 회전시킵니다.
            triangle.rotation.z += 0.02;

            // 화면에 렌더링
            renderer.render(scene, camera);
        }

        // 애니메이션 시작
        animate();

        // 8. 브라우저 창 크기가 바뀔 때 대응하는 리사이즈 이벤트
        window.addEventListener('resize', onWindowResize, false);

        function onWindowResize() {
            const width = window.innerWidth;
            const height = window.innerHeight;
            const newAspect = width / height;

            // 카메라의 경계면을 재조정하여 창 크기가 바뀌어도 삼각형이 찌그러지지 않게 방지합니다.
            camera.left = -newAspect;
            camera.right = newAspect;
            camera.top = 1;
            camera.bottom = -1;
            camera.updateProjectionMatrix();

            renderer.setSize(width, height);
        }
    </script>
</body>
</html>
```
<img width="1920" height="1030" alt="03" src="https://github.com/user-attachments/assets/a12a1fb4-6c18-4d4b-9737-40f222381f74" />

---

# 4. r3f.js를 활용하여 회전하는 삼각형을 만드시오.(WEBGPU 사용)
## vite.config.ts 
```
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  optimizeDeps: {
    exclude: ['three'],
  },
})
```

## App.tsx 
```
import { useRef, useMemo } from 'react'
import { Canvas, useFrame } from '@react-three/fiber'
import * as THREE from 'three'
import { WebGPURenderer } from 'three/webgpu'

function RainbowTriangle() {
  const meshRef = useRef<THREE.Mesh>(null!)

  const geometry = useMemo(() => {
    const geo = new THREE.BufferGeometry()
    const size = 1.5
    const h = (Math.sqrt(3) / 2) * size

    const vertices = new Float32Array([
       0,         h * 0.667,  0,
      -size / 2, -h * 0.333,  0,
       size / 2, -h * 0.333,  0,
    ])
    const colors = new Float32Array([
      1.0, 0.0, 0.0,  // 빨강
      0.0, 1.0, 0.0,  // 초록
      0.0, 0.0, 1.0,  // 파랑
    ])

    geo.setAttribute('position', new THREE.BufferAttribute(vertices, 3))
    geo.setAttribute('color',    new THREE.BufferAttribute(colors,    3))
    geo.setIndex([0, 1, 2])
    return geo
  }, [])

  useFrame((_, delta) => {
    meshRef.current.rotation.z -= delta * 0.8
  })

  return (
    <mesh ref={meshRef} geometry={geometry}>
      <meshBasicMaterial vertexColors side={THREE.DoubleSide} />
    </mesh>
  )
}

export default function App() {
  return (
    <div style={{
      width: '100vw', height: '100vh',
      background: '#0a0a0f',
      display: 'flex', flexDirection: 'column',
      alignItems: 'center', justifyContent: 'center',
    }}>
      <h1 style={{ color: '#fff', marginBottom: '1rem' }}>
        ⚡ WebGPU Rainbow Triangle
      </h1>
      <div style={{ width: 500, height: 500, borderRadius: '1rem', overflow: 'hidden' }}>
        <Canvas
          camera={{ position: [0, 0, 4], fov: 50 }}
          gl={(canvas) => {
            const renderer = new WebGPURenderer({
              canvas: canvas as HTMLCanvasElement,
              antialias: true,
            })
            renderer.init().then(() => console.log('✅ WebGPU OK!'))
            return renderer as unknown as THREE.WebGLRenderer
          }}
        >
          <color attach="background" args={['#0a0a0f']} />
          <RainbowTriangle />
        </Canvas>
      </div>
    </div>
  )
}
```
<img width="1920" height="1030" alt="04" src="https://github.com/user-attachments/assets/06364912-a7b9-4d73-ac72-766a3c6e5beb" />
