# Fluent Bit
로그, 메트릭, 이벤트를 수집하여 가공하고 원하는 목적지로 전달하는 경량 에이전트

## Fluent Bit 전체 구조
* Input: 로그 읽기
* Parser: 로그 구조화
* Filter: 로그 수정, 필요한 정보 필터
* Buffer: 목적지 시스템 장애 대응, 순간적인 트래픽 폭증, 네트워크 및 처리 효율성 향상 목적 (Chunk 단위 전송)
  * Memory Buffer: 빠르지만 프로세스가 죽으면 데이터 소실
  * Filesystem Buffer: 느리지만 장애 시 복구 가능
* Output: 최종 목적지 전달
* 수집(Input) → 파싱(Parser) → 가공(Filter) → 버퍼(Buffer) → 전송(Output)
* Retry: 로그 전송에 실패하는 경우 Chunk 버리지 않고 다시 전송을 시도하는 기능

## Buffer Overflow
* Buffer Overflow는 Input이 로그를 수집하는 속도가 Output이 전송하는 속도보다 빨라 버퍼가 가득 차는 현상
* 장애 원인
  * Input 로그 폭증
  * Output 장애, 처리 속도가 느림
  * `Mem_Buf_Limit` 등 메모리 관련 환경변수 설정 누락

## Backpressure
* Output 처리 속도가 느려져 Input 영향을 주는 현상