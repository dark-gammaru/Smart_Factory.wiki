좌상단 FractionMode
월드에 StaticMesh 놓은 뒤 클릭, Fracture 툴에서 New -> Uniform
Uniform Voronoi를 적절한 값으로 조절(조각 수), Fracture


생성된 GeometryCollection의 설정 변경
Collisions_Mass as Density : true -> 질량을 밀도로 설정 -> 조각마다 다른 무게?, 기본값


**Collisions_Mass : 전체 무게** -> 크기가 비교적 작거나 클 경우 적절히 변경

Collision Object Reduction Percentage : 50.0 -> 실제 크기보다 작은 콜라이더 원활한 파괴를 위함

**Removal_RemoveOnMaxSleep : true** -> 완전히 정지 후 제거

**Sleep Min Max : X, Y = -100** -> 정지 판정 움직임 임계값. 음수일 경우 모두 같음.

**Removal Duaration : 2.0, 3.0** -> 완전 정지 후 2~3초 뒤 사라짐, 약 5초정도 소요


만들어진 GeometryCollection으로 Blueprint생성, BP_~~~~GC
CollisionPresets를 ChaosWreck로 변경