# 블록체인 거래소 프로젝트 계획서

## 프로젝트 개요
**프로젝트명**: MiniExchange  
**개발팀**: 대학생 2인팀  
**개발 기간**: 12주  
**목표**: Next.js와 Web3 기술을 활용한 이더리움 기반 토큰 교환 플랫폼 개발

- 사용자가 토큰을 교환(스왑)하는 서비스를 제공합니다
- 기존 블록체인 네트워크를 활용합니다 (이더리움, 폴리곤 등)
- 사용자는 거래 수수료(가스비)를 지불하지만, 이는 네트워크의 검증자/채굴자에게 지급됩니다
- 채굴자가 아닌 중개자 역할을 합니다
- 블록체인에 거래를 전송하고 검증된 결과를 사용자에게 보여줍니다
- 블록의 생성이나 검증 과정에는 직접 참여하지 않습니다

---

## 1. 기술 스택

### 프론트엔드
- **Next.js**: React 기반 프레임워크
- **React**: UI 컴포넌트 구현
- **TailwindCSS**: 스타일링
- **ethers.js**: 블록체인 연동

### 백엔드
- **Next.js API Routes**: 서버리스 함수
- **localStorage**: 거래 내역 저장 (MVP 단계)

### 인프라
- **Vercel**: 웹 호스팅
- **Alchemy**: 이더리움 노드 연결

---

## 2. 프로젝트 디렉토리 구조

```
/miniexchange
│
├── /public                # 정적 파일
│   ├── /images            # 로고 및 이미지
│   └── /icons             # 토큰 아이콘
│
├── /pages                 # Next.js 페이지
│   ├── _app.js            # 앱 진입점
│   ├── index.js           # 홈페이지/메인 화면
│   ├── swap.js            # 토큰 스왑 페이지
│   ├── portfolio.js       # 사용자 포트폴리오 페이지
│   └── /api               # API 라우트
│       ├── tokens.js      # 지원 토큰 목록
│       └── prices.js      # 토큰 가격 정보
│
├── /components            # React 컴포넌트
│   ├── /layout            # 레이아웃 컴포넌트
│   │   ├── Header.js      # 헤더 컴포넌트
│   │   └── Footer.js      # 푸터 컴포넌트
│   │
│   ├── /wallet            # 지갑 관련 컴포넌트
│   │   ├── WalletConnect.js  # 지갑 연결 버튼
│   │   └── AccountInfo.js    # 계정 정보 표시
│   │
│   ├── /swap              # 스왑 관련 컴포넌트
│   │   ├── SwapInterface.js  # 스왑 인터페이스
│   │   ├── TokenSelector.js  # 토큰 선택기
│   │   └── PriceInfo.js      # 가격 정보 표시
│   │
│   ├── /ui                # UI 컴포넌트
│   │   ├── Button.js      # 버튼 컴포넌트
│   │   ├── Card.js        # 카드 컴포넌트
│   │   └── Modal.js       # 모달 컴포넌트
│   │
│   └── /charts            # 차트 컴포넌트
│       └── PriceChart.js  # 가격 차트
│
├── /hooks                 # 커스텀 React 훅
│   ├── useWeb3.js         # Web3 연결 훅
│   ├── useTokens.js       # 토큰 정보 훅
│   └── useSwap.js         # 스왑 기능 훅
│
├── /utils                 # 유틸리티 함수
│   ├── web3.js            # Web3 유틸리티
│   ├── tokens.js          # 토큰 관련 유틸리티
│   ├── formatters.js      # 데이터 포맷 함수
│   └── constants.js       # 상수 값
│
├── /styles                # 스타일
│   └── globals.css        # 전역 스타일
│
├── .env.local             # 환경 변수 (git에서 제외)
├── next.config.js         # Next.js 설정
├── tailwind.config.js     # TailwindCSS 설정
├── package.json           # 프로젝트 의존성
└── README.md              # 프로젝트 설명
```

---

## 3. 주요 기능 상세

### 사용자 인증 & 지갑 연결
- MetaMask 지갑 연결
- 사용자 주소 및 잔액 표시
- 네트워크 상태 확인 및 변경 요청
- 연결 상태 저장 (로컬 스토리지)

### 토큰 목록 및 잔액 조회
- 지원되는 ERC20 토큰 목록 표시
- 사용자의 토큰 잔액 자동 조회
- 토큰 검색 및 필터링 기능
- 커스텀 토큰 추가 기능

### 토큰 스왑 (교환)
- 입력/출력 토큰 선택
- 실시간 가격 정보 및 환율 표시
- 슬리피지 설정
- 거래 확인 및 서명 절차
- 트랜잭션 진행 상황 모니터링

### 거래 내역
- 사용자의 과거 거래 내역 표시
- 트랜잭션 해시 및 상태 확인
- 이더스캔 링크 제공

### 차트 및 데이터 시각화
- 간단한 가격 차트 (Recharts 활용)
- 24시간 가격 변동 표시
- 기본적인 거래량 정보

---

## 4. 개발 일정

### 1단계: 기획 및 학습 (2주)
- **1주차**: 프로젝트 범위 설정 및 기술 스택 학습
  - 블록체인 및 Web3 기본 개념 학습
  - Next.js 및 ethers.js 학습
  - 프로젝트 구조 설계
- **2주차**: 개발 환경 구축 및 역할 분담
  - 개발 환경 세팅
  - API 키 발급 (Alchemy)
  - 깃허브 저장소 설정
  - 상세 태스크 분배

### 2단계: MVP 개발 (6주)
- **3주차**: 기본 UI 구현 및 지갑 연결
  - 레이아웃 구성
  - 지갑 연결 기능 구현
  - 기본 스타일링 적용
- **4주차**: 토큰 목록 및 잔액 조회 기능
  - 토큰 목록 API 구현
  - 토큰 잔액 조회 기능 구현
  - 토큰 선택 UI 구현
- **5-6주차**: 토큰 스왑 기능 구현
  - 가격 조회 로직 구현
  - 스왑 인터페이스 구현
  - 트랜잭션 로직 구현
- **7-8주차**: 거래 내역 및 포트폴리오 화면
  - 거래 내역 저장 및 표시
  - 간단한 포트폴리오 화면 구현
  - 차트 컴포넌트 통합

### 3단계: 기능 개선 및 테스트 (3주)
- **9주차**: 기능 테스트 및 버그 수정
  - 테스트넷에서 전체 기능 테스트
  - 주요 버그 수정
  - 에러 처리 개선
- **10주차**: UI/UX 개선
  - 사용자 피드백 수집
  - 디자인 개선
  - 반응형 디자인 적용
- **11주차**: 최적화 및 추가 기능
  - 성능 최적화
  - 코드 리팩토링
  - 시간이 허락하는 경우 추가 기능 구현

### 4단계: 마무리 및 발표 준비 (1주)
- **12주차**: 최종 테스트 및 발표 준비
  - 최종 버그 수정
  - 프로젝트 문서화
  - 발표 자료 준비
  - 시연 준비

---

## 5. 주요 코드 구현 예시

### 지갑 연결 구현 (hooks/useWeb3.js)
```javascript
import { useState, useEffect } from 'react';
import { ethers } from 'ethers';

export function useWeb3() {
  const [account, setAccount] = useState(null);
  const [provider, setProvider] = useState(null);
  const [network, setNetwork] = useState(null);
  const [connected, setConnected] = useState(false);
  
  const connectWallet = async () => {
    if (typeof window.ethereum !== 'undefined') {
      try {
        const accounts = await window.ethereum.request({ 
          method: 'eth_requestAccounts' 
        });
        
        const provider = new ethers.providers.Web3Provider(window.ethereum);
        const network = await provider.getNetwork();
        
        setAccount(accounts[0]);
        setProvider(provider);
        setNetwork(network);
        setConnected(true);
        
        return { account: accounts[0], provider, network };
      } catch (error) {
        console.error("지갑 연결 오류:", error);
        return null;
      }
    } else {
      alert("메타마스크를 설치해주세요!");
      return null;
    }
  };
  
  // 네트워크 변경, 계정 변경 이벤트 처리
  useEffect(() => {
    if (window.ethereum) {
      window.ethereum.on('accountsChanged', (accounts) => {
        if (accounts.length > 0) {
          setAccount(accounts[0]);
        } else {
          setAccount(null);
          setConnected(false);
        }
      });
      
      window.ethereum.on('chainChanged', () => {
        window.location.reload();
      });
    }
    
    return () => {
      if (window.ethereum) {
        window.ethereum.removeAllListeners();
      }
    };
  }, []);
  
  return { 
    account, 
    provider, 
    network, 
    connected, 
    connectWallet 
  };
}
```

### 토큰 스왑 구현 (hooks/useSwap.js)
```javascript
import { useState } from 'react';
import { ethers } from 'ethers';
import { UNISWAP_ROUTER_ABI, UNISWAP_ROUTER_ADDRESS } from '../utils/constants';
import { approveToken } from '../utils/tokens';

export function useSwap(provider, account) {
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(null);
  const [txHash, setTxHash] = useState(null);
  
  const executeSwap = async (
    tokenInAddress, 
    tokenOutAddress, 
    amountIn, 
    slippage = 0.5 // 기본 슬리피지 0.5%
  ) => {
    if (!provider || !account) {
      setError("지갑이 연결되지 않았습니다");
      return null;
    }
    
    setLoading(true);
    setError(null);
    setTxHash(null);
    
    try {
      const signer = provider.getSigner();
      
      // 라우터 컨트랙트 인스턴스 생성
      const router = new ethers.Contract(
        UNISWAP_ROUTER_ADDRESS,
        UNISWAP_ROUTER_ABI,
        signer
      );
      
      // 토큰 승인 (approve)
      await approveToken(tokenInAddress, UNISWAP_ROUTER_ADDRESS, amountIn, signer);
      
      // 예상 출력량 계산
      const amounts = await router.getAmountsOut(amountIn, [tokenInAddress, tokenOutAddress]);
      const amountOutMin = amounts[1].mul(ethers.BigNumber.from(1000 - slippage * 10)).div(1000);
      
      // 스왑 경로
      const path = [tokenInAddress, tokenOutAddress];
      
      // 10분 후 만료
      const deadline = Math.floor(Date.now() / 1000) + 60 * 10;
      
      // 스왑 트랜잭션 전송
      const tx = await router.swapExactTokensForTokens(
        amountIn,
        amountOutMin,
        path,
        account,
        deadline,
        { gasLimit: 250000 }
      );
      
      setTxHash(tx.hash);
      
      // 트랜잭션 결과 기다리기
      const receipt = await tx.wait();
      
      // 거래 내역 저장
      saveTransaction({
        hash: tx.hash,
        from: account,
        tokenIn: tokenInAddress,
        tokenOut: tokenOutAddress,
        amountIn: ethers.utils.formatEther(amountIn),
        status: receipt.status,
        timestamp: Date.now()
      });
      
      setLoading(false);
      return receipt;
    } catch (err) {
      console.error("스왑 오류:", err);
      setError(err.message);
      setLoading(false);
      return null;
    }
  };
  
  // 로컬 스토리지에 거래 내역 저장
  const saveTransaction = (txData) => {
    const transactions = JSON.parse(
      localStorage.getItem('transactions') || '[]'
    );
    transactions.push(txData);
    localStorage.setItem('transactions', JSON.stringify(transactions));
  };
  
  return { 
    executeSwap, 
    loading, 
    error, 
    txHash 
  };
}
```

---

## 6. 리스크 및 대응 방안

### 기술적 리스크
- **블록체인 네트워크 지연**: 거래 확인 상태 표시 및 사용자 안내
- **메타마스크 연결 문제**: 명확한 오류 메시지 및 가이드 제공
- **API 한도 초과**: 캐싱 구현 및 요청 최적화

### 보안 리스크
- **스마트 컨트랙트 취약점**: 검증된 라이브러리 및 프로토콜 활용
- **프론트러닝**: 적절한 슬리피지 설정 제공
- **사용자 오류**: 거래 확인 단계 및 명확한 UI 제공

### 현실적 제약
- **개발 시간 제한**: MVP 집중 및 단계적 기능 확장
- **미숙한 UX**: 사용자 테스트 및 피드백 적극 수용
- **테스트 환경 제약**: 테스트넷 활용 및 소액 거래 테스트

---

## 7. 확장 가능성

### 향후 고려할 수 있는 기능
- **다중 블록체인 지원**: 폴리곤, BSC 등 추가
- **더 많은 지갑 연동**: WalletConnect 통합
- **고급 차트 기능**: 캔들스틱 차트 및 기술적 분석 도구
- **토큰 목록 확장**: 더 많은 토큰 지원 및 커스텀 토큰 추가
- **가스비 최적화 도구**: 가스비 추정 및 최적화 제안

---

## 8. 결론

이 프로젝트는 대학생 2인 팀이 12주 동안 블록체인 거래소의 핵심 기능을 구현하는 것을 목표로 합니다. Next.js와 ethers.js를 활용하여 사용자 친화적인 인터페이스를 구축하고, 이더리움 기반 토큰 교환 기능을 제공합니다.

실제 운영 단계의 거래소보다는 학습과 포트폴리오 구축에 중점을 둔 프로젝트로, 블록체인과 Web3 기술에 대한 이해를 높이고 실무 경험을 쌓는데 중점을 둡니다.

단계적인 접근 방식과 명확한 역할 분담으로 제한된 리소스 내에서 효율적으로 프로젝트를 완성할 수 있을 것으로 기대합니다.